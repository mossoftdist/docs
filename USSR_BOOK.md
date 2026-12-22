# The USSR programming language and operating system

*From a command at the prompt to a system on bare metal*

## Before you begin

A USSR session can start with `print(_): "Hello"` on a development computer. The same line can appear on the console of a PC that booted Moscow, the project's own kernel. Between those two prompts sit a compiler, a bytecode format, several runtimes, a file system, and a desktop. This book follows those connections. Its subject is the software project called USSR, short for Unified Shell Script REPL.

USSR treats the command as its basic unit of work. Commands can be typed at the prompt, saved in a source file, collected into a block, or called from another command. That idea reaches far beyond console utilities. Moscow's cron daemon interprets a command block as a scheduled job. Petersburg turns window events into callbacks in the same language. A document editor and a disk partitioner can both be written in USSR, even though the devices beneath them do very different work.

Start on a hosted system if you want to learn the language. Use a virtual machine for the Moscow exercises. The later chapters assume familiarity with files, command lines, and basic programming. They explain how USSR arranges those ideas, including where to look when moving an application between runtimes.

The book describes the repository at commit `cf4734c437f04fb4d5b9e4bd3600233f38627a52`. The source guide at the end links to that revision. Commands marked **Host shell** are for your operating system's shell. Those marked **USSR** are source or interactive commands. **Rush** is Moscow's shell. The three USSR examples were checked in source and compiled form with the available hosted build. The C example and Belarus image exercise were also run. Moscow and desktop walkthroughs follow the pinned documentation.

[Project README] · [Documentation index] · [Repository map]

## I. The language

### The command line is a program

On Ubuntu, start in the checkout and build the hosted interpreter. The build below gives you the console runtime. The desktop exercises later specify the additional Petersburg build options.

**Host shell**

```sh
make -f ussr-ubuntu.mk ussr
./ussr
```

At the USSR prompt, enter the following four commands. The resulting output is `72`.

**USSR · panels.su**

```ussr
set(panels): 3
set(width): 24
mul(total): panels width
print(_): total
```

Read `mul(total): panels width` from the outside in. `mul` names the command. `total` names the variable for its result. The values after the colon are the inputs, separated by spaces. A bare name such as `panels` supplies the variable’s value. The quoted argument `"panels"` passes the literal string. The underscore is the convention for results you do not need. `print` does its useful work at the console, so the example discards its return value.

Save those lines in `panels.su`. Exit the REPL with Ctrl+D on Unix, then run `./ussr panels.su` in the host shell. The source preserves the same command order as the interactive session. Add comments with `#`. Use quotes for whitespace inside an argument. When a square bracket remains open at the prompt, the continuation prompt lets you finish the block across several lines.

A command can use a computed value directly. In `print(_): {panels * width}`, braces mark an expression. In `print(_): "panels * width"`, quotes preserve the text. This distinction becomes important in a shell where filenames, commands, and expressions often share a line. Inside an expression, `=` is equality. Write `set` to assign a variable. Integer arithmetic uses signed 64-bit values and wraps for addition, subtraction, and multiplication. Division with `/` produces a real. Boolean `&&` and `||` evaluate both operands, so use an `if` block when the first test must guard a second operation.

The hosted shell has conveniences such as aliases and startup code in `kiev.su`. When turning a prompt experiment into a script, spell out its commands and dependencies. Shell aliases apply to typed lines. A script should produce the same result in a fresh session.

[User manual] · [Built-in commands]

### Blocks, entry points, and results

A square-bracket block is a list of commands. In an `if`, the condition controls whether that list runs. In a `while`, the condition is tested again before each iteration. A function definition pairs a name and parameters with a block. The same result-slot notation applies when you call it. A function can assign its return variable, or return early with `return(_): value`.

Consider a list of notebooks. Each has a name and a page count, and the program should print the total. The loop below keeps the index, current record, and running total in the function's scope. The entry function constructs the data and hands it over.

**USSR · shelf.su**

```ussr
sum_pages(total): notes [
    set(total): 0
    len(n): notes
    set(i): 0
    while(_): {i < n} [
        at(note): notes i
        getf(pages): note "pages"
        add(total): total pages
        add(i): i 1
    ]
]

init(ret): argc argv [
    struct(Note): "name:string" "pages:number"
    vec(notes): "Note"
    new(first): "Note" "Moscow" 12
    new(second): "Note" "Kazan" 8
    push(_): notes first
    push(_): notes second
    sum_pages(pages): notes
    print(_): pages
    encode(text): notes
    print(_): text
    set(ret): 0
]
```

The first line of output is `20`. The second is a serialized vector with the two notes. The host receives status zero. `argc` and `argv` are the argument count and argument vector. There are no options to parse in this version, but the two-parameter entry makes its shape match the entry expected by the linker later.

A source file with an `init` function starts in that function. Move executable setup into `init` or into a helper it calls. For instance, declaring `Note` above the entry as a standalone command would leave construction inside `init` without a registered type. Use `init` also to initialize shared variables. A function's parameters and result are local. Names it assigns are local unless declared global. A name it only reads is looked up globally. If a callback depends on a value initialized in another function, check the scope before looking for a scheduling problem.

A second form of block is useful when ordinary conditionals are too narrow a model. `@[ ... ] [ ... ]` supplies the second command list to commands in the first. The control list can specify how or when to evaluate the body. The manual shows a `chain` controller that forwards results through a series of commands. Moscow uses the same notation to attach a schedule to a job. In both cases the body is a command list that the controller can use as an argument.

[User manual] · [Glossary]

### Records, collections, and UNO

`struct` names an object's shape. `new` fills fields in declaration order, `getf` reads by name, and `setf` checks the new value against the declared type. In the notebook example, a name is text and a page count is a number. A typed vector created with `vec(notes): "Note"` checks what you push into it. Pass `""` to create a vector for mixed values. Vectors are zero-indexed, and `pop` on an empty vector is a runtime error.

A struct or vector value refers to a shared object. After `set(alias): first`, editing `alias` also changes the record reached through `first`. This makes it cheap to hand a collection to a helper. It also means that a snapshot requires an explicit copy. For the acyclic data in `shelf.su`, the text returned by `encode` is one way to record a snapshot independently of later edits.

UNO names this textual representation. It preserves record types and field names. In the printed vector, the outer brackets enclose two records, and each record holds its name and page count.

```text
[Note{name=`Moscow`,pages=12},Note{name=`Kazan`,pages=8}]
```

Backticks delimit strings inside UNO. A single-quoted UNO literal can also appear in USSR source. Double quotes there denote a regular string. With the expected struct definitions available, `decode` converts serialized data back into values. UNO is a good fit for finite data such as package manifests and guest configuration. Treat its model as a description of values. It cannot preserve an arbitrary graph of live resources and references.

For a collection that must be queried in key order, USSR has a B+ tree value. A vector keeps insertion order and uses position. A tree associates a value with a number or string key and can find a range or a nearest neighbor. If the notebook list grows into an index, store each record using the name as its key. Then use `btkeys` or `btrange` to walk the part of the index you need. Reusing an existing key replaces its value. Pay attention to duplicate names before making names the entire index.

```ussr
btree(index):
btput(_): index "Moscow" 12
btput(_): index "Kazan" 8
btget(pages): index "Kazan"
print(_): pages
```

The B+ tree builtin is an in-memory value. Belarus uses trees while managing files and free space on a disk. Dubna KV is a file-backed store for application records. Those layers have different lifetimes. Choose an in-memory collection for transient work, UNO for readable structured data, and a storage API when records must survive program exit.

[User manual] · [Object, vector, and UNO design] · [Belarus README] · [Dubna README]

### Work that finishes later

A short program proceeds from one command to the next. A graphical tool and a network service spend much of their time waiting for input. The hosted USSR scheduler gives a script separate scheduled processes that can run when a timer, child process, or event becomes ready.

**USSR · wait.su**

```ussr
delay_value(r): value ms [
    sleep(_): ms
    set(r): value
]

init(ret): argc argv [
    async(slow): delay_value "slow" 50
    async(fast): delay_value "fast" 5
    await(first): fast
    print(_): first
    await(second): slow
    print(_): second
    set(ret): 0
]
```

`async` starts a scheduled call and returns its process identifier. `await` obtains that process's result, waiting if necessary. The output here is `fast` then `slow`. The order is determined by which identifiers the parent awaits. Reversing those two awaits would change the display order even if the short sleep still finished first. This is a useful pattern when fetching several pieces of data that the interface must display in a predictable order.

The documentation describes `async` as starting with a copy of the caller's variable scope. Pass the values a worker needs and use its return value to report completion. `load` starts a program from a separate source file with fresh scope and selects an entry from an explicit name, a `process` declaration, or `init`. These processes belong to a runtime scheduler. Moscow also has kernel tasks, which explain a different level of execution.

When a script fails, read the source location and the command stack first. A name in parentheses might receive a value of the wrong type several calls before the reported error. A missing runtime command, by comparison, may indicate that the executable and its script come from different builds. Keep I/O, argument validation, and computations in distinct functions where it makes a failing call easy to reproduce.

[User manual] · [Standard library] · [VM specification]

## II. Toolchain and project storage

### From source to bytecode

A USSR source file goes through preprocessing, tokenization, and parsing. The compiler works from the parsed command lists and expressions. It produces instructions for the USSR Universal Assembly model, UUASM, which describes operations such as loading a constant, moving values between registers, branching, calling a function, or invoking a command supplied by the runtime. At execution time the VM reads instruction records and updates its registers, instruction position, and call frames.

The VM is the boundary you cross when turning a source file into an executable artifact. Use `-c` to save the compiled program. Run both forms during development and compare their output.

**Host shell**

```sh
./ussr shelf.su > shelf.source.txt
./ussr -c shelf.su shelf.ru
./ussr shelf.ru > shelf.bytecode.txt
diff -u shelf.source.txt shelf.bytecode.txt
```

| Form | Purpose |
|:--|:--|
| `.su` | Human-readable USSR source, including preprocessing directives |
| `.ua` / `.uuasm` | Textual assembly for inspecting or assembling VM instructions |
| `.ru` | Serialized program for a compatible USSR VM |
| `.uno` | Structured object, scalar, or vector data |

A `.ru` file records more than instructions. The format specifies constants, names, function metadata, and source mapping alongside the code. Its header identifies the format and VM ABI. Its integers have a specified byte order and its instructions occupy eight bytes each in the documented format. The loader validates sizes and format fields and checks a CRC. That checksum detects damage to the file. Run artifacts from sources you trust, with any needed permissions enforced by the execution environment.

A compatible VM must also provide the commands your program needs. Consider a GUI script that calls a Petersburg widget. Saving it as bytecode removes the need to parse the script on launch. The widget still depends on the Petersburg runtime backend. When moving a binary between environments, check the ABI first and then the commands or native libraries required by the application.

[Bytecode architecture] · [UUASM specification] · [VM specification] · [.ru file format]

### Linking and bootstrapping

The linker takes already-compiled `.ru` modules and builds one `.ru`. A linker script specifies the output, the module and function to use as the entry, and the member files. Here `board.ru` exports `init` with the argument count and vector, and `store.ru` supplies other functions.

**USSR · link-board.su**

```ussr
output_name(_): "board-app.ru"
add_entry(_): "board.ru init"
add_binary(_): "board.ru"
add_binary(_): "store.ru"
link(_)
```

Run `./ussr --link link-board.su`. Relative paths in the script resolve against its own directory. The linker resolves direct cross-module calls to uniquely named functions with matching arity. A call already bound inside its module keeps that target. The selected entry must arrange any initialization it needs. Linking combines bytecode and its metadata. Host commands are still supplied at run time.

The bundled compiler and runtime have counterparts inside the repository. **Russia** is the self-hosting effort. It implements the preprocessor, front end, compiler, and interpreter in USSR. The bootstrap documents show which stages are written in the language and which services a stage needs from its host. A stage can reproduce an artifact or execute a test program on a host even when a particular host service still comes from native code. Testing self-hosting therefore involves checking both output and the exact command used for each stage.

**USA** makes another route to the same VM. It translates C, with documented C99, C11, and GNU feature coverage, into `.ru`. It supplies headers and a small C library. In its model, an address indexes a VM-backed memory vector. Calls within the generated program use the VM's call machinery. That is a different execution model from a native C executable using Moscow's Linux-compatible system-call layer.

**C · hello.c**

```c
#include <stdio.h>

int main(void)
{
    puts("Hello from C on the USSR VM");
    return 0;
}
```

**Host shell**

```sh
./ussr src/usa/usa.su -o hello.ru hello.c
./ussr hello.ru
```

The compiled example prints one greeting. In a port, test the required headers, library functions, and C semantics before building the entire application. The USA README lists accepted flags, including flags that are recognized for build compatibility without implementing their usual effects.

[.ru file format] · [Bootstrap stage M5] · [Self-hosting notes] · [USA README]

### Packages, builds, and version history

A source tree has three types of maintenance. A build describes how to derive artifacts. A package describes which files and dependencies to distribute. Version control records how the source changed. USSR gives each of those jobs a separate tool.

**China's make command** can interpret build recipes in Moscow. From Rush, `make(_): "docs"` selects the `docs` target of `Makefile`, and `make(_): "Build.mk docs"` selects a file and target together. With an empty argument list the target is `all` in `Makefile`. It understands a documented subset of make rules, prerequisites, and recipes. Use host GNU make when following the repository's Moscow build instructions.

**Ural** manages packages. The `box.uno` manifest identifies the package, version, dependencies, and optional entry. A repository publishes a package archive and manifest with an index. A `.ural` artifact is a ZIP archive with the package's naming convention. Ural uses SQLite for its package index and installation records. Its repository trust policy uses HTTPS and an explicit list of servers. The recorded FNV-1a values are integrity checks for accidental damage. Treat package authorship and repository trust as decisions made before installation.

**Ver** is a distributed version-control client. Its native repository is `.ver/repo.kv`, a Dubna KV database. You can inspect changes, stage files, commit, create a branch, and switch offline. An empty `add` stages changes under the project root. To stage selectively, give one or more paths. Review staged content with `diff --cached` before committing.

**Rush · in a scratch project directory**

```ussr
ver(_): "init"
ver(_): "add shelf.su"
ver(_): "diff --cached"
ver(_): "commit -m 'Add notebook report'"
```

For a Git remote, `ver(_): "clone https://github.com/notlibrary/USSR.git"` selects Git Smart HTTP. Ver stores the repository in its own database and talks to the remote using Ryazan. An ordinary Git CLI checkout uses a separate directory. The bridge supports the current branch's pull and push workflow. It stops on divergent history. The README documents authentication through environment variables and the limits on merges, file types, and transferred history. Use a test repository for your first push so you can inspect the branch and resulting commit independently.

[China README] · [Packaging guide] · [Ural README] · [Ver README] · [Contributing guide]

## III. Moscow

### Booting a system that runs USSR

Moscow is the amd64 kernel in this repository. On the BIOS path, a NASM loader brings up the native VM runtime, which runs the precompiled kernel `moscow.ru`. Moscow mounts a Belarus root and starts Rush. A UEFI path enters through an EFI loader with a firmware framebuffer. On the live ISO the root runs from memory, so modifications disappear on reboot. An installed root uses disk storage.

The build produces different artifacts for different entry points. `moscow.img` is the boot image. `ussr.img` is a raw disk image that puts the boot image ahead of a Belarus partition. `ussr.iso` carries optical boot material and its disk image. Save the exact filename along with the VM configuration when reporting a boot issue. Media attached as a CD, a disk, or a USB device can exercise different paths even when the file bytes look similar.

**Host shell · from the checkout on Ubuntu**

```sh
make -f ussr-ubuntu.mk ussr
make -f moscow.mk -j4 STRICT=1
sh src/moscow/run.sh
```

Install the build prerequisites from the Moscow README first. The full image needs more than the host interpreter, including NASM, tools for native libraries and Linux programs, and ISO creation tools. `STRICT=1` requires all image components to build. The launcher starts a VM with serial output on the terminal. Use serial logs to locate a startup failure before working on desktop behavior.

In Rush, the following commands explore the booted system with read-only operations.

**Rush**

```ussr
uname(_):
mount(_):
ls(_): "/bin"
dmesg(_):
```

`uname` identifies the system, `mount` describes the active Belarus root, `ls` shows installed programs, and `dmesg` displays the early boot log that Moscow retains. For a persistent experiment, use the installer with a disposable virtual disk. Keep a clean copy of the disk image so another test can start from the same state.

Three execution paths matter after boot.

| Runtime | How you meet it |
|:--|:--|
| NASM VM | Runs Rush and supported native-ABI `.ru` programs |
| Native `/bin/ussr` | A C build of the interpreter running as a Linux-ABI program under Moscow |
| Russia | USSR-written runtime used for compatibility bytecode and some source fallback |

When native `/bin/ussr` is installed, Rush can compile source through it and run the result on the NASM VM if the commands are available. Russia handles supported fallback paths, including command sets that the NASM runtime lacks. `run(_): "ussr" "app.su"` explicitly selects the C interpreter. The separate Linux-ABI program loader supports a subset of the interfaces expected by selected native programs. The documented behavior of a given program depends on which path launches it.

[Moscow README] · [China README] · [Self-hosting notes]

### Disks, files, and synthetic devices

A raw disk, its partition table, and a file system are different structures. **Stalin** manages the partition table and recognizes file-system signatures. **Belarus** formats a file-system region and stores directories, inodes, and file blocks there. A Belarus inode uses a B+ tree to locate data blocks. The same USSR implementation works on host disk-image files and through Moscow's sector I/O interface. That lets you prepare and check the contents of a system image from a hosted interpreter.

This exercise uses a fresh image file. Start in the checkout and make sure `notebook-lab.img` is a new path. With `shelf.su` saved, build a small volume, place the source in it, and examine its directory tree.

**Host shell**

```sh
./ussr src/stalin/stalin.su mkimg notebook-lab.img 64M
./ussr src/stalin/stalin.su init notebook-lab.img mbr
./ussr src/stalin/stalin.su add notebook-lab.img --type belarus
./ussr src/belarus/belarus.su mkfs notebook-lab.img --part 1
./ussr src/belarus/belarus.su put notebook-lab.img shelf.su /shelf.su
./ussr src/belarus/belarus.su tree notebook-lab.img /
./ussr src/belarus/belarus.su fsck notebook-lab.img
```

`show` in Stalin reads the outer layout. `tree` in Belarus reads the files within it. If a file is missing, distinguish an incorrect partition selection from a missing file in the file-system tree. Working against a regular image file makes that separation visible without writing a physical disk.

Moscow routes some paths under `/dev` to the kernel. A file handle still lets a program read or write bytes, but each device supplies its own behavior.

| Path | Read behavior | Write behavior |
|:--|:--|:--|
| `/dev/null` | End of file | Discards bytes |
| `/dev/zero` | Supplies zero bytes | Discards bytes |
| `/dev/entropy` | Drains a shared 256-byte boot buffer, then reaches EOF | Read-only |
| `/dev/prng` | Supplies bytes from `prng64_xrp32` | Read-only |

The kernel collects startup samples and uses the first to seed its generator. It exposes the remaining samples through the finite entropy buffer. Give the zero and PRNG devices a byte count. A read returns at most 64 KiB, and the entropy device can return fewer bytes than requested. This pseudorandom stream supplies general-purpose data. Programs handling cryptographic keys and secrets require a cryptographic randomness source.

**Rush**

```ussr
read_bytes(zeros): "/dev/zero" 16
len(n): zeros
print(_): n
```

Physical block devices also appear in `/dev`. The documented USB driver exposes one supported mass-storage device present on a direct xHCI root port at boot as `/dev/sdi`. The China `dd` command can write a whole image from byte zero of a suitable destination. That overwrites its existing layout. The illustrative disk exercise above stays in a separate image file. For a hardware write, first verify the device, its capacity, and its contents from the current boot.

[Stalin README] · [Belarus README] · [Moscow README] · [China README]

### From a link to a running service

A Moscow service depends on several layers that can be checked independently. Ethernet provides the local link. DHCP supplies the IP configuration when a supported interface comes up and the network has a responder. Routing and DNS make a remote host reachable by name. Murmansk decides whether traffic is allowed. The listener and application handle the protocol. Check the lowest layer that could explain the observation. A certificate error after a connection starts belongs higher in the stack than a missing address.

Murmansk is written in USSR and embedded in Moscow's networking stack. It reads its rules in order and uses the first match. Each direction has a fallback policy. If you add an allow rule for a service, check the rules before it, then check the VM's host-side port forwarding if connections originate outside the guest.

Moscow's daemon interface manages foreground services installed under `/bin/daemons`. `start`, `stop`, `restart`, and `status` describe the service lifecycle. A list in `/etc/daemons.conf` controls which services start at boot. A valid daemon executable can still fail because its configuration, supporting libraries, or network endpoint is missing. Use the status and service output together.

| Service | Role |
|:--|:--|
| `crond` | Runs due jobs from `/etc/crontab.su`. Enabled by default with an empty stock crontab. |
| `ntpd` | Queries an NTP server and updates Moscow's UTC wall clock. |
| `dnsd` | Listens for IPv4 UDP DNS requests and forwards them to an upstream resolver. |
| `smtpd` | Accepts SMTP mail over the network and delivers it to configured local Maildirs. |
| `sshd` | Authenticates the configured operator and provides a persistent USSR command session. |
| `bftpd` | Serves explicit FTPS for clients such as FileZilla. |
| `round` | Serves the installed Novgorod board over HTTPS after deployment. |

FTP over TLS and file copy over SSH are separate service paths. Kaliningrad can log in over SSH or use `--scp` to copy files through an SSH connection. Check the server's documented identity verification and transfer mode when configuring the client. Tatarstan's IMAP and SMTP account settings are a separate mail-client interface. Moscow's `smtpd` delivers mail to local Maildirs. Reading those remotely through IMAP would require an IMAP service.

#### Letting cron call a block

Place these entries in `/etc/crontab.su` on a test Moscow installation. Each controller gives the scheduler an interval and anchor. Its second list supplies the commands to run when due.

**USSR · /etc/crontab.su**

```ussr
@[ cron(_): "1d from 19h0min" ]
[
    print(_): "Daily review"
]

@[ cron(_): "1y from 6M0d" ]
[
    print(_): "June review"
]
```

The first entry runs daily at 19:00 UTC. The second runs on June 1 at 00:00 UTC. For up to one day, the anchor uses an hour and minute. Longer intervals use a month and zero-based day offset. The capital `M` means month, so `6M0d` means the first day of month six. The daemon reads the current file each minute. Check `daemon(_): "crond status"` and verify the system's UTC clock before debugging an otherwise valid schedule.

[Moscow README] · [Daemon documentation] · [Murmansk README] · [SSH daemon README] · [FTPS daemon README] · [Kaliningrad README]

### The ROUND web stack

Follow a request from a browser to a forum running on Moscow. **Ryazan** handles the HTTP client and TLS side of the exchange. **Ukraine** accepts HTTP requests and dispatches them to an application. **Novgorod** implements the forum, including boards, posts and their attachments. **Omsk** reads uploaded images and produces JPEG thumbnails, allowing the original file to be served as a separate resource. **Dubna** supplies a PostgreSQL client and an embedded key-value store. The project calls this collection **ROUND**, taking the name from Ryazan, Omsk, Ukraine, Novgorod, and Dubna.

The deployment path determines the data store. A standalone Moscow installation uses `round_deploy(_):` and certificates in or below `/home/ted` as specified in the deployment README. It writes configuration for the `round` daemon and stores posts in Dubna KV inside `/var/round`. When backing up, stop the service and include the board configuration and media as well as the posts database. A writable disk matters because a live ISO's storage is temporary.

The Ubuntu deployment independently compiles the five components and links them into `ROUND.ru`. It runs the binary with systemd as `round.service`. The deploy script can configure the PostgreSQL path and use an existing Certbot certificate. It takes over HTTPS from Apache in that deployment, so read the migration instructions before using it on a host that already serves other sites. Both deployments put the same forum behind a different set of system services.

Distinguish successful HTTPS from successful posting. Try the board in a controlled environment, send a text-only test post, and reload it. The first request exercises the network, TLS and route. The form submission exercises write access and the application store. An attached image would additionally exercise decode, thumbnail generation, and media paths. The checks help identify which layer failed without having to infer it from an empty web page.

[Ryazan README] · [Novgorod README] · [ROUND deployment] · [Omsk README] · [Dubna README]

### Running a guest with KHV

KHV lives in the first Moscow kernel and uses AMD SVM with nested paging. Its Control Room runs on the host desktop. On an eligible machine, open it from Kremlin or type `kvh(_):` in Rush as master administrator. In the project's supported configuration, KHV checks the CPU and firmware capabilities and rejects a reported hypervisor. A normal Moscow session in VirtualBox can be used to learn the desktop. Plan the KHV exercise on eligible hardware.

A guest has a UNO record under `/home/ted/khv` with its CPU, RAM, and boot devices. The filename identifies the guest. A guest can have one virtual CPU and up to 512 MiB. The Control Room can create a configuration for the included serial echo demo. Start that first and type into its serial window. Pause and resume preserve the guest's CPU state and memory. Stop releases the slot and discards RAM.

The ISO boot path adds considerably more hardware behavior. SeaBIOS starts from a ROM, probes the guest machine, and reads the boot media through emulated ATAPI. Linux changes CPU modes, discovers memory and interrupt controllers, and needs a virtual interrupt to wake from idle. It then reaches userspace and starts the standard shell. The repository records a Tiny Core CorePure64 17.1 run with SeaBIOS and 512 MiB under emulated SVM. The test reached the VGA prompt `tc@box:~$` and entered `uname` through the virtual keyboard. The output was `Linux`.

A visible shell is a stronger milestone than the kernel printing a banner. BIOS, bootloader, kernel, userspace, display, and keyboard have all participated. The run documents one image and test setup. KHV remains experimental, with physical AMD hardware validation still called out in its README. Use a trusted guest image and make sure the Control Room can start and stop the serial demo before attempting an ISO.

[KHV README] · [Moscow README]

## IV. The desktop and its applications

### Drawing, editing, and selecting a file

Petersburg gives a USSR application windows, callbacks, widgets, and a drawing canvas. The runtime owns handles for controls. An app can create a textbox, bind a handler to a change event, and let the runtime schedule the handler. Standard controls handle focused input and resizing. Apps that draw complex content can paint on a canvas and interpret pointer coordinates themselves. On hosted Windows and Linux, Petersburg uses GLFW and OpenGL. In Moscow, its backend renders to a firmware framebuffer with a software renderer.

Run `./ussr src/petersburg/examples/hello.su` with a GUI-enabled host build for the shortest path to a window. Inspect the example and follow the order of setup, callback registration, and `run(_):`. A scheduled callback may run after the UI has changed, so check the current selection or window state at the point where you use it. The source, executable, and GUI backend need to agree on the available native commands.

**Kremlin** is a desktop drawn on a Petersburg canvas. Its icons reflect files and directories in `~/kremlin`, and `.kl` launcher files open applications. On Moscow, a text file such as the welcome document opens through the configured editor path. Its bottom panel offers the application menu, pinned items, and a clock. A live desktop can be used to explore, while changes that should survive shutdown belong on an installed root.

**Mbltishi** provides terminal windows. On a host it has a terminal emulator model and a headless test path. In Moscow it offers access to Rush and a mouse-driven clipboard workflow. Drag over terminal text and release to copy it, then right-click in the terminal to paste. The desktop clipboard can share text with cooperating text editors, spreadsheets, and drawing tools. The text clipboard and Kremlin's file operations represent distinct kinds of selection.

**Tver** uses two panes so you can see a source and destination before copying or moving. Tab switches the active pane, Insert marks a row, and F5 or F6 copies or moves to the other pane. The application checks for destination name collisions. Its directory and file operations call the standard library. The file listing, focus cursor, and marked rows are useful clues when debugging an operation that affected a different item than expected.

[Petersburg README] · [Petersburg subproject notes] · [Kremlin README] · [Mbltishi README] · [Tver README] · [Moscow README]

### A document, a sheet, and a drawing

Novosibirsk, Siberia, and Tula share a tool kit, but each defines a different document. In Novosibirsk the main units are paragraphs and wrapped lines. In Siberia they are rows, columns, formulas, and cell formats. In Tula they are geometric entities arranged in drawing coordinates. A canvas lets each program display the content in its native terms.

| Application | Working formats | Try first |
|:--|:--|:--|
| Novosibirsk | Flat OpenDocument text `.fodt` and plain `.txt` | Write two paragraphs, select one, and change its alignment. |
| Siberia | OpenDocument `.ods` and `.fods`, and CSV | Enter values and a formula, then format a range and resize a column by dragging its header boundary. |
| Tula | ASCII DXF | Draw a line and circle with snaps enabled and add a text label. |

Format support matters when exchanging files. Novosibirsk accepts Flat ODF text. To open an ordinary zipped ODF text document, save a flat copy in another editor first. Plain text keeps the writing in a form any editor can open, while losing document styling. CSV is a values-only exchange format. In Siberia, use an OpenDocument spreadsheet to retain formulas. Interoperability of styles is limited, so reopen an important exported file before sharing it.

All three programs provide **File → Print Preview** and a printer toolbar button. A4 is the default paper size. The selector offers A3, A5, Letter, and Legal as well. The destination defaults to **Print to PDF**. The canvas shows how the actual document fits its pages. Novosibirsk wraps and aligns paragraphs, Siberia divides the sheet into landscape pages across rows and columns, and Tula fits the drawing to a landscape page. Click **Print** and choose the PDF path. Moscow offers PDF output, and the hosted README describes the installed-printer path on Windows.

To check a document before sharing, compare the print preview to the exported PDF. Look for a wrapped paragraph, a formula at a page boundary, or a small label near the edge of a drawing. If the preview and PDF differ, record the paper format and the smallest document that reproduces the difference.

[Novosibirsk README] · [Siberia README] · [Tula README]

### Kazan and the web

Kazan fetches HTTP and HTTPS through Ryazan. It scans HTML into a tree of elements, attributes, and text. Its CSS stage computes supported style rules, and its layout stage draws on a Petersburg canvas. Form fields are edited in native widgets. Open a marked form row to reach text fields, text areas, checkboxes, and submit buttons. The README lists the supported submission encodings and unsupported controls.

Script support has a separate path. Kazan compiles a subset of JavaScript to WebAssembly, validates the resulting module, and runs it in a limited interpreter. A controlled host interface passes values and DOM operations between the script and the browser. Boundaries on document size, asset fetching, validation, and instruction coverage help make the behavior predictable. The CSS engine understands common selectors and cascade rules. Layout, JavaScript APIs, and browser compatibility remain partial. A particular web page may depend on APIs or styles outside those subsets.

The built-in demo is a controlled way to exercise the pipeline. With a current Petersburg-enabled build, serve the example from the checkout on loopback, then open it in Kazan.

**Host shell · two terminals**

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory src/kazan
./ussr src/kazan/kazan.su http://127.0.0.1:8080/demo.html
```

The example shows a colored heading and `WASM 42`. Double-click **Run script**. A text change to **Clicked** and a title change to **Success** distinguish a working script callback from a page that merely loaded. Open a text selection or use the URL box's selection shortcuts to check input independently of layout.

Kazan can display PNG, JPEG, and GIF images within its documented limits. The **Downloads** window shows a session's transfers, including progress and speed. Files are placed in the user's Downloads folder. On a GitHub release page, expand **Assets**, then double-click a filename. Kazan reads the release’s same-origin asset fragment for those links. Ctrl+H opens the persisted history, which uses Dubna KV. This is a useful echo of Ver and ROUND. Three very different applications use the same embedded persistence layer to keep small sets of structured records.

[Kazan README] · [Ryazan README] · [Petersburg README] · [Dubna README]

### Smaller tools and a way to read the tree

**Tatarstan Mail** presents an account and folder tree, a threaded subject list, and a plain-text message preview. Adding an account and composing a message happen in separate windows. Account details persist while passwords stay in memory. Configure it with the mail provider's IMAP and SMTP settings. Use a test account to check the two directions separately. Receiving a message proves that the IMAP setup works. Sending it exercises SMTP and its transport settings.

**Klin** demonstrates how much interaction fits into one canvas. Casual, scientific, and programmer modes share the displayed value. Switch to programmer mode to see the same integer in decimal, hexadecimal, octal, and binary.

**KGB** uses a plain directory of Markdown files as a small fact store. A leaf folder represents an object. Parent folders represent categories whose notes can contribute inherited facts. The file layout is the index a reader navigates. Try it on a few related hardware devices before committing to a category hierarchy.

**Sochi** is a networked preferans game. One player's instance hosts the table, and peers discover it on the LAN or join by address. The README documents a bot mode that lets one person try a table. It illustrates a network program with game state at a peer and a user interface at every seat.

**Lenin** is the project's model-assisted code experimentation tool. The root README records an iterative process of refining prompts and assessing generated candidates. The implementation can run from the Moscow ISO when the native runtime is present. With no model configuration it prints usage. A scoring suite matters when using its refinement workflow. A candidate that satisfies a narrow test has only demonstrated the behavior that test checks.

To study the source, reproduce one behavior and trace it. In the interpreter, see where the command name resolves. In a desktop app, follow one event through its handler and canvas update. In Moscow, identify which program runs the command and which runtime executes it. Then repeat the test using one fresh file or a disposable VM.

[Tatarstan README] · [Klin README] · [KGB README] · [Sochi README] · [Lenin README] · [Project README]

## Reference

### A route through the repository

| To understand | Start with |
|:--|:--|
| Calls, blocks, scope and scheduling | [User manual], [Built-in commands], [Standard library] |
| Source layout and development workflow | [Repository map], [Contributing guide], [Roadmap] |
| Instruction dispatch and VM contracts | [Bytecode architecture], [UUASM specification], [VM specification] |
| Loading or linking a `.ru` | [.ru file format] |
| Rebuilding the interpreter in USSR | [Bootstrap stage M5], [Self-hosting notes] |
| Storage on a virtual disk | [Stalin README], [Belarus README], [Moscow README] |
| A job or daemon that starts at boot | [Daemon documentation] |
| A window or callback | [Petersburg README] |
| The limits of a browser or web deployment | [Kazan README], [ROUND deployment] |
| Changes across releases | [Changelog] |

#### Terms used throughout the book

- **ABI**. The contract between a compiled program and its runtime. A `.ru` loader checks the VM ABI before execution.
- **Block**. A list of USSR commands between square brackets. Advanced control blocks pass a body list to control commands.
- **Built-in command**. An operation supplied by the runtime. A compiled call can depend on the availability of that operation.
- **Canvas**. A drawable surface. An app using one can lay out text or shapes and turn pointer positions into actions.
- **Kernel task**. An execution unit managed by Moscow. Hosted USSR scheduled processes belong to the interpreter's scheduler.
- **Runtime**. The VM and the commands and services it provides to a program. Moscow supports several runtime paths.
- **UNO**. A textual representation of numbers, strings, structures, vectors, and related data values.
- **UUASM**. The assembly notation for the USSR VM's instruction model.

#### Working from the pinned sources

The [project README] describes the scope and philosophy. The [documentation index] links to the manuals in `docs/`. The component links in the chapters go straight to the corresponding README on the pinned tree. The [changelog] provides the release history. When the behavior of a newer build differs, check its source revision before applying a command or assuming the same limitation.

After reading, revisit the notebook example. Add a field, preserve compatibility with an older data file, or report notes sorted by name. Test source and bytecode together. Place the working source in a scratch Belarus image, and use the tree and checker to inspect it. Then boot Moscow and run names from Rush until you can trace each command to its program or built-in. This small path crosses the same boundaries as the larger applications in the repository.

[Project README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/README.md
[Documentation index]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/README.md
[Repository map]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/REPOSITORY_MAP.md
[User manual]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/USSR_USER_MANUAL.md
[Built-in commands]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/BUILTINS.md
[Glossary]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/GLOSSARY.md
[Standard library]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/LIBRARY.md
[Object, vector, and UNO design]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/USSR-oop-vectors-uno-design.md
[VM specification]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/USSR_VM_SPEC.md
[Bytecode architecture]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/USSR_BYTECODE_ARCHITECTURE.md
[UUASM specification]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/USSR_UUASM_SPEC.md
[.ru file format]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/RU_BYTECODE_FORMAT.md
[Bootstrap stage M5]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/BOOTSTRAP_M5.md
[Self-hosting notes]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/BOOTSTRAP_SELFHOST.md
[Packaging guide]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/PACKAGING.md
[Contributing guide]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/CONTRIBUTING.md
[Roadmap]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/ROADMAP.md
[Changelog]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/docs/CHANGELOG.md
[Daemon documentation]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/moscow/daemons/README.md
[SSH daemon README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/moscow/daemons/sshd/README.md
[FTPS daemon README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/moscow/daemons/bftpd/README.md
[ROUND deployment]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/novgorod/deploy/README.md
[KHV README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/moscow/khv/README.md
[Petersburg subproject notes]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/petersburg/README-SUBPROJ.md
[Belarus README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/belarus/README.md
[China README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/china/README.md
[Dubna README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/dubna/README.md
[Kaliningrad README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/kaliningrad/README.md
[Kazan README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/kazan/README.md
[KGB README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/kgb/README.md
[Klin README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/klin/README.md
[Kremlin README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/kremlin/README.md
[Lenin README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/lenin/README.md
[Mbltishi README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/Mbltishi/README.md
[Moscow README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/moscow/README.md
[Murmansk README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/murmansk/README.md
[Novgorod README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/novgorod/README.md
[Novosibirsk README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/novosibirsk/README.md
[Omsk README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/omsk/README.md
[Petersburg README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/petersburg/README.md
[Ryazan README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/ryazan/README.md
[Siberia README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/siberia/README.md
[Sochi README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/sochi/README.md
[Stalin README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/stalin/README.md
[Tatarstan README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/tatarstan/README.md
[Tula README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/tula/README.md
[Tver README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/tver/README.md
[Ural README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/ural/README.md
[USA README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/usa/README.md
[Ver README]: https://github.com/notlibrary/USSR/blob/cf4734c437f04fb4d5b9e4bd3600233f38627a52/src/ver/README.md
