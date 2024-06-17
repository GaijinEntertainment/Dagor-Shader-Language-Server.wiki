This is the wiki of the **Dagor Shader Language Server**.

## About this wiki

The goal of this wiki is to make it easier to understand how this project works. When I explain something, I try to give you some context, but I won't describe the underlying technologies in detail. For this, most pages have a _Useful resources_ section, where you can find links that give you more in-depth explanations. In these wiki pages, I'd like to focus on the project structure, ideas behind decisions, tips, and tricks.

## The language server

This is a language server which can be used to add language support features for **DSHL** and **HLSL** to any IDEs that support the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/). If you want to know more about the language server's features, read the [README.md](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Server/blob/main/README.md) file. The language server is published under the **BSD-3** license, which you can read in the [LICENSE](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Server/blob/main/LICENSE) file. Extension that use this language server are already available for [VS Code](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio-Code), and for [Visual Studio](https://github.com/GaijinEntertainment/Dagor-Shader-Language-Support-for-Visual-Studio). They are published in the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=gaijin.GaijinDagorShaderLanguageSupportVS), and the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=gaijin.dagor-shader-language-support), but you can install them directly from your IDE.

## Language Server Protocol

The Language Server Protocol is basically a specification which standardizes IDE features like code completion, formatting, go to definition, etc. It splits the execution to 2 parts: the client and the server. The client is an IDE-specific extension which starts the language server and sends requests towards it as the user interacts with the source code. The language server (don't confuse it with web servers) answers those requests. This means that although the client is IDE-specific, it's very thin and the language server does the heavy lifting, like analyzing the source code. The Language Server Protocol has many advantages:
* the language server runs in a different process, therefore it won't block the IDE if the analyzation takes a lot of time
* the communication is standardized, so the language server doesn't have to know the IDE's API and doesn't have to be written in the same language
* don't have to write the language features for all the IDEs, you have to write the language server only once, and all client can use it

## Reporting bugs

If you find a bug, create an issue, but please give me as much information as possible. If it's not obvious, what's the cause of the problem, please include information, like the operating system, create screenshots or videos, or anything that might be helpful.

## Useful resources

* [HLSL documentation](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl)
* [DirectX Shader Compiler Wiki](https://github.com/microsoft/DirectXShaderCompiler/wiki)
* [DirectX Specs](https://microsoft.github.io/DirectX-Specs/)