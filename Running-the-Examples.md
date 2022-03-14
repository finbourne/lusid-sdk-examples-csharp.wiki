This repository contains examples that demonstrate how to call the LUSID API. The full tutorial series can be found at https://www.lusid.com/app/resources/tutorials.

## Running the Tutorials

The tutorials can be run as tests from within the [`src`](https://github.com/finbourne/lusid-sdk-examples-csharp/tree/master/src) folder. First set up your [API credentials](https://github.com/finbourne/lusid-sdk-examples-csharp/wiki/API-Credentials) (if using a `secrets.json` file place this in the `src` folder) and then run the tests using the following command:

```
$ dotnet test -v n
```

### Docker
The tutorials can also be run using `docker`. Build and run the container using `docker-compose`

```
$ docker-compose up --build && docker-compose rm -f
```

Alernatively run using `docker` commands

Build the container
```
$ docker build -t finbourne/lusid-sdk-examples-csharp .
```

Run the tests
```
$ docker run --rm -it --name lusid-sdk-examples-csharp -v `pwd`:/usr/src finbourne/lusid-sdk-examples-csharp
```