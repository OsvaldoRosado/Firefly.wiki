# Introduction
The majority of Firefly is a typical MEAN stack installation. The main difference lies in the Firefly Server's interaction with a Firefly Processing Server, which operates on a typical ASP.NET setup. This guide will assist you in setting up Firefly Server and Firefly Processing Server locally or on a cloud hosting service.

# Firefly Server
## Requirements
Hosts using Node.JS 0.12+ and NPM on Windows, Mac OS X, and Linux should be able to run the Firefly Server. 
Firefly Server requires a connection to a MongoDB database. The database does not need any pre-configuring. Firefly Server will create collections in the database as necessary.

## Cloud Hosting Setup
When using a cloud hosting service, such as Windows Azure, you may be able to run Firefly directly from this repository without code modifications. Use your provider's continuous deployment functionality to link your hosting to this repository's release branch (or your own fork). Your provider should automatically prepare Firefly's dependencies and determine how to run it from the contents of the `package.json` file. 

You will need to configure Firefly in this production setup through the use of environment variables. See **Configuring Firefly Server** below for more information.

## Manual Setup
Acquire the latest stable version of Firefly by pulling the contents of the release branch of this repository to a folder on your desired hosting machine. From this folder, run the command `npm install` to install Firefly's dependencies. At this point, Firefly will need to be configured. See **Configuring Firefly Server** below for more information.

After configuring your installation, you can run Firefly with `npm start`.

## Configuring Firefly Server
Firefly has a multitude of configuration options that affect its running. You will likely need to change these configuration options before being able to run Firefly Server on your own. These configuration options can be modified in `config.ts` or in environment variables. In development environments we suggest modifying `config.ts`. In production environments we suggest using environment variables, to keep production values for these options out of your repository.

For a full listing of configuration options see `config.ts`. Below we describe the most important to get running:
To change any of these options, modify the variable with the given name or supply an environment variable to your system with the given name.
- **DEFAULT_PORT** - The port used for hosting when the `PORT` environment variable is not set. Can only be set in `config.ts`. Default: 8080
- **MAIN_DOMAIN** - The domain production Firefly Server is hosted on. Default: http://onfirefly.ws
- **PROCESSING_SERVER** - The address the Firefly Processing Server can be reached at. Default: http://vm.onfirefly.ws
- **FILE_SERVER** - The base address where uploaded presentation files are kept. Default: https://fireflypresentations.blob.core.windows.net
- **CAS_AUTH_URL** - The CAS server to trust for Firefly logins. Default: https://cas-auth.rpi.edu/cas
- **CAS_AUTH_DOMAIN** - The domain associated with the CAS server being used. Default: rpi.edu
- **SESSION_SECRET** - A key to use for protecting cookie data. Default: localhost secret
- **APP_ADDRESS** - The current hosting address. Default: http://localhost:8080

In addition to these there is a special configuration option for the MongoDB connection string. By default this connection string can be supplied in two ways. It can be the contents of a file named `db_connection.txt` in the Firefly Server root folder. This file is marked in the `.gitignore` file to ensure it does not end up in your git repository. It can also be supplied in an environment variable named `MONGODB_CONNECTION_STRING`. When using an environment variable the carrot character can be used for escaping special characters on Windows.

**NOTE:** If you do not supply the MongoDB connection string Firefly Server will refuse to start.

# Firefly Processing Server
## Requirements
Firefly Processing Server has only been tested on Windows Server 2008 R2, which is the only supported operating system for running it. It requires IIS 7.5 with ASP.NET functionality. .NET Framework 4.5.2 is required as well. 

An install of LibreOffice is also required on the system, only version 4.4.x has been tested and is supported. Furthermore, Unoconv(https://github.com/dagwieers/unoconv) is required to be available at `C:\Unoconv\unoconv.py`. The Python installation embedded in LibreOffice should be placed in your PATH.

You must also have an API key for Windows Azure Blob Storage. Firefly Processing Server will expect your connection string to be stored in the environment variable `AZURE_STORAGE_CONNECTION`. Your Blob Storage account must have a container named `convert` available.

The Firefly Processing Server Visual Studio Solution has only been tested and is supported on Visual Studio 2015.

## Install
- Acquire the latest Firefly Processing Server source from https://github.com/OsvaldoRosado/FireflyProcessing
- Open `FireflyProcessing.sln` in Visual Studio 2015.
- In the Solution Explorer, right-click the FireflyProcessing project and select Publish to use the Web Deploy wizard for deploying to your IIS installation. 
    - This is the most common method of IIS ASP.NET application deployment, but your configuration may vary. Ask your network administrator if your environment is specialized or for the values to use in the Web Deploy wizard.
- Update your Firefly Server configuration to use your newly available Firefly Processing Server address for hosting.

## Tips
- We suggest not connecting this server to the public Internet, or blocking all incoming traffic on your firewall from your external NIC. It is a good idea to connect this server to your primary Firefly Server by means of a private Intranet.
- It is a good idea to keep Unoconv running in server mode as a service on your server. This will improve conversion time as an instance of LibreOffice will stay ready for conversion at all times.