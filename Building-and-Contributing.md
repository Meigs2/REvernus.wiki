## Building REvernus:
Because there is no public release of REvernus (at the time of writing) you will need to build REvernus yourself.

In order to build REvernus you will need:
1. Visual Studio 2019 Community Edition / Preview
    * Ensure you have the .Net Desktop Development Workload checked while installing. Under "Individual Components" verify that ".NET Core 3.0 Development Tools" is checked! 
    * If you already have Visual Studio installed but not the development environment or aren't sure if you have it installed correctly, open the Visual Studio installer and under "more" click modify and add the .Net Desktop Development Workload and ensure ".NET Core 3.0 Development Tools" is checked.

And that's basically it. Open REvernus.sln, hit F5 (or press the play button that has "REvernus" next to it) and it should build and run! If you want to try the latest unreleased features, building off of the `develop` branch will be what you want to do. Beware, changes there can be breaking. If you have any issues let us know in the Discord and we'll try to help!

## Contributing

We're accepting contributions! If you wish to contribute please read the following:
1. Fork the repo on your Github
1. Download and open your forked project in Visual Studio
1. This isn't necessary, but I'd recommend to get the Github extension in Visual Studio and sign in there. You can then use the Team Manager in Visual Studio to manage your repo without having to use the command line. If you don't want to, all good.
1. Pull changes from Origin's develop into your develop.
1. If making major changes/implementations, fork from your develop into a new branch and contribute there. If you're making small changes, developing directly on develop is fine.
    * DO NOT develop off of master. Master is for official releases and will most likely not contain the latest changes.
1. Once you're done, merge back into your develop and make a Pull Request from your develop into Origin's develop.
1. If changes need to be made, they will be detailed in the Pull Request.
1. Wait for the request to be accepted/rejected.

That's about everything you need to know! If you have any questions, don't be afraid to ask in the Discord.