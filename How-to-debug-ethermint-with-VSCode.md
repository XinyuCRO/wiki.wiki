

https://github.com/XinyuCRO/wiki/assets/91446598/efcd6d15-c1b9-468f-8684-93398b2d8540



# Build, run the binary with debug build

First, need a binary with a debug build, so that VSCode can attach to it and debug.

There are several ways to achieve this, you can either use `go build` to build yourself,

```bash
go build -o ./build/ethermintd ./cmd/ethermintd
```

or use the build command in `Makefile` 

```bash
COSMOS_BUILD_OPTIONS=nooptimization,nostrip make build
```

or use the provided script in the root dir, to run the build and then start a local node

```bash
# make sure the GOPATH/bin is in the PATH, otherwise won't find ethermind binary
COSMOS_BUILD_OPTIONS=nooptimization,nostrip sh ./init.sh
```

> `COSMOS_BUILD_OPTIONS` is used in the Makefile to produce a build with debug info
> 

# Add launch config

Create a `.vscode/launch.json` in the project root folder

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Attach to Process",
            "type": "go",
            "request": "attach",
            "mode": "local",
            "cwd": "${workspaceFolder}",
            "trace": "verbose",
        },
    ]
}
```

# Attach process

With the `ethermintd` running, we can use VSCode to attach this process to remote debugging

In VSCode, Command Bar → Debug: Start Debugging, type the `ethermintd` in the search bar, you can attach to it, and make breakpoints


