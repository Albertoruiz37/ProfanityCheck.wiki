## Architecture Diagram 
![Architecture diagram](https://imgur.com/a/UlB32rT)
## App demonstration
1. clone repository to your local machine.
2. Restore all NuGet packages.
3. Modify database connection to your local path(it uses an MDF file integrated into the app.
4. Run the app I implemented Swagger so you will be able to see and test all available API endpoints.

Note: there is a test project that you can use to validate that everything is ok, I also included some documentation to make it clear.

## AWS deployment documentation.
this is the following official [AWS](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/dotnet-core-tutorial.html) to deploy a net core app.

## Deployment Diagram
![Architecture Diagram](https://imgur.com/a/U4ffKFC)

## Propose any ideas on how to improve the performance or resilience of the service
* Improve the search algorithm for the banned words may be using precalculated REGEX and building them dynamically according to the text.
* Better separation of the components.
* If needed implement a SQL external database to improve performance.

##implement or propose health and performance metrics to monitor the service
* I'd propose to use [Health check netcore](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/monitor-app-health)