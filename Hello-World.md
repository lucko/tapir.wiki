You've got to start somewhere!

### Installation

Add `tapir.jar` to your mods folder, then restart your server. You shouldn't need to change the default configuration, but it might be worth having a quick look.

### First start

All things going well, your startup log should contain output similar to this:

```
[tapir]: Loading configuration...
[tapir]: Scanning the classpath to resolve default package imports...
[tapir]: Initialising script controller...
[tapir]: Creating new script environment at config\tapir\scripts (...)
[tapir]: Done!
```

This simply indicates that tapir has loaded correctly.

### Hello World

In [traditional fashion](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program), the first script we'll write will just simply output "Hello World" to the console when it runs.

Scripts have to be written in the "scripts directory". By default, this can be found at `config/tapir/scripts` - although the logging output will tell you exactly where it is when tapir first starts.

Navigate to this directory, and create a new file called `init.js` - this is the initialisation script. This script is "watched" by default, and is used to load other scripts.

Just creating this file should result in the script being loaded by tapir. You should see something like this in your console.

```
[tapir]: [LOADER] Loaded script: init.js
```

Now, let's add some code.

#### init.js
```javascript

// print a message to the console
logger.info("Hello world!")

```

You can then just press save, and the script will be reloaded. We should see some logging output in the console.

```
[tapir]: [LOADER] Reloaded script: init.js
[tapir]: [init] Hello world!
```

It works!

We can make changes to this code, and just "save" the file to have the script be reloaded.