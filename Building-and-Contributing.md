# Building REvernus:
Because there is no public release of REvernus (at the time of writing) you will need to build REvernus yourself.

In order to build REvernus you will need:
1. Visual Studio 2019 Community Edition / Preview
    * Ensure you have the .Net Desktop Development Workload checked while installing. Under "Individual Components" verify that ".NET Core 3.0 Development Tools" is checked! 
    * If you already have Visual Studio installed but not the development environment or aren't sure if you have it installed correctly, open the Visual Studio installer and under "more" click modify and add the .Net Desktop Development Workload and ensure ".NET Core 3.0 Development Tools" is checked.

And that's basically it. Download and extract the project to a folder, open REvernus.sln, hit F5 (or press the play button that has "REvernus" next to it) and it should build and run! If you want to try the latest unreleased features, building off of the `develop` branch will be what you want to do. Beware, changes there can be volatile and may break things. If you have any issues let us know in the Discord and we'll try to help!

## Common Issues
1. If you have downloaded REvernus from source and try to open the project, and are getting errors about missing modules, "unsupported" things, etc, ensure you have the .Net Desktop Development Workload checked in your installation of Visual Studio! Visual Studio can't find code related to desktop development, and wont let you load or build the project.

# Contributing

We're accepting contributions! If you wish to contribute please read the following:
1. Fork the repo to your Github
1. Download and open your forked project in Visual Studio. See the [Project Troubleshooting](https://youtu.be/Ewbx4OW3YEY) page
1. This isn't necessary, but I'd recommend to get the Github extension in Visual Studio and sign in there. You can then use the Team Manager in Visual Studio to manage your repo without having to use the command line. If you don't want to, all good.
1. Pull changes from Origin's develop into your develop.
1. Fork from your develop into a new branch and contribute there.
    * DO NOT develop off of master. Master is for official releases and will most likely not contain the latest changes.
1. Once you're done, merge back into your develop and make a Pull Request from your develop into Origin's develop.
1. If changes need to be made, they will be detailed in the Pull Request.
1. Wait for the request to be accepted/rejected.

## Contribution Guidelines
* Please try to write neat, well formatted code. Sloppily written code may be asked to be refactored and/or rewritten.
* Follow the [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions) when formatting your code. Contributions that do not conform will be asked to change.
* PR's should be well written and thoroughly but concisely describe what your changes do. **Poorly written PR's will be required to be revised before your code is even looked at.**

These are general guidelines to help try and keep the codebase nice and clean. If you have any questions, as always, dont be afraid to ask in the Discord!