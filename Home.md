Welcome to the Trustmark Tools Deployer Tutorial!

This tutorial contains basic instructions on how to use the _Trustmark Tools Deployer_ to deploy a _Trust Policy Authoring Tool_ (TPAT) and a _Trustmark Assessment Tool_ (TAT) in a virtualized container using [Docker](https://www.docker.com/).

## What is the TPAT?

TPAT is open source software that supports the _trustmark framework_. It was developed by the [Georgia Tech Research Institute (GTRI)](https://gtri.gatech.edu/) under the [Trustmark Initiative](https://trustmarkinitiative.org/). Using TPAT, you can develop and publish information sharing trust policies that conform to the [Trustmark Framework Technical Specification](https://trustmarkinitiative.org/specifications/trustmark-framework/).

TPAT source code is available at [https://github.com/Trustmark-Initiative/tpat](https://github.com/Trustmark-Initiative/tpat), and TPAT user documentation is available at [https://github.com/Trustmark-Initiative/tpat/wiki](https://github.com/Trustmark-Initiative/tpat/wiki).

## What is the TAT?

TAT is open source software that supports performing assessments with the _trustmark framework_. It was developed by the [Georgia Tech Research Institute (GTRI)](https://gtri.gatech.edu/) under the [Trustmark Initiative](https://trustmarkinitiative.org/). Using TAT, you can assess organizations against the requirements within TIPs and TDs that have been published in a Trust Policy Authoring Tool (TPAT).  

TAT source code is available at [https://github.com/Trustmark-Initiative/tat](https://github.com/Trustmark-Initiative/tat), and TAT user documentation is available at [https://github.com/Trustmark-Initiative/tat/wiki](https://github.com/Trustmark-Initiative/tat/wiki).

## How do I deploy the Trustmark Tools using the Trustmark Tools Deployer?

You can deploy an instance of the Trustmark Tools by following the instructions below.

> **TIP**: The Trustmark Tools software, Deployer software, and this documentation are all under active development. We plan to add more detail to these instructions over time as needed. If you have any questions or encounter any problems while following these instructions, contact us at help@trustmarkinitiative.org.

### Step 1: Install _Docker Compose_ on Your System

If Docker Compose is not already installed on your system, then you must install it. Installation instructions for various platforms are available at [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/).

> **TIP**: If you are running Linux, you may want to install Docker Compose through the standard package management system for your Linux distribution, rather than installing it directly from the Docker website.

### Step 2: Download the Trustmark Tools Deployer onto Your System

If you are comfortable using [git](https://git-scm.com/), you can clone a copy of the Trustmark Tools Deployer onto your system from its GitHub repository [here](https://github.com/Trustmark-Initiative/trustmark-tools-deploy).

If you are unfamiliar with git or you would prefer not to use git, then you can download the deployer as a ZIP archive. Simply go to [https://github.com/Trustmark-Initiative/trustmark-tools-deploy/archive/master.zip](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/archive/master.zip) and unzip the downloaded file into a suitable location on your local filesystem.

> **TIP**: From this point onward, these instructions will assume that your local copy of the Trustmark Tools Deployer is in a directory named ``trustmark-tools-deploy``. If your deployer location is different from this, then you will need to adjust your actions accordingly for each step.

### Step 3: Configure each tool you are deploying if necessary by editing files found within the respective directories for each tool ``trustmark-tools-deploy/tpat`` and ``trustmark-tools-deploy/tat``. 
 * [How to Configure the TPAT](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki/How-to-Configure-the-TPAT)
 * [How to Configure the TAT](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki/How-to-Configure-the-TAT)

> **TIP**: Each 2.0 tool requires configuring to be logged into via Open ID Connect, specifically via a Trustmark configured Keycloak server.  You will need to update the contents of the ``application.properties`` file for each application with the appropriate configuration URL for your Keycloak server, as well as the client name used for that tool, if it differs from the default values.

> **TIP**: If you want to play with the framework and tools in a sandbox on a laptop, it's recommended you download the previous version of this deployer that deployed 1.* versions of the tools, as they can be configured to login via username/passwords configured inside config files.

### Step 4: Build Your Trustmark Tools Docker Images

In a terminal window on your local machine, go into your ``trustmark-tools-deploy`` directory and run ``docker-compose build``.

> **TIP**: This step and the following step assume that you are NOT familiar with the Docker Compose command-line interface (CLI). Docker Compose is a powerful tool with many advanced capabilities that are beyond the scope of this tutorial, and for certain advanced deployment scenarios, you may need to use Docker Compose in a more sophisticated manner. To see a complete list of Docker Compose CLI options, run ``docker-compose --help`` in your terminal window. For a more detailed overview of the Docker Compose CLI, see [https://docs.docker.com/compose/reference/overview/](https://docs.docker.com/compose/reference/overview/).

### Step 5: Start Your Docker Images

After ``docker-compose build`` has finished, you can start all Trustmark Tools using the Docker Compose CLI by running ``docker-compose up``; you can also start individual tools by specifying them as an additional parameter such as ``docker-compose up tpat``. If you run this command as shown, then your terminal window will display the contents of all of your tools system log file as it runs. On most systems, the tools takes approximately 60-90 seconds to start up. 

At this point, you should be able to navigate to the tools URLs in a Web browser and login using the username and password that you set in Step 3 of this tutorial.

> **TIP**: If you are using a default deployer on a test system, the following two URLs should work for the tools:
>  * [TPAT](http://localhost:8080/tpat)
>  * [TAT](http://localhost:8081/tat)

> **TIP**: If you started your TAT Docker Image by running ``docker-compose up`` as indicated above, then you should be able to shut down the TAT Docker Image by pressing ``Ctrl+c`` in the terminal window.

> **TIP**: When using Docker to manage an Internet-accessible service, it is typical to set up a [proxy server](https://en.wikipedia.org/wiki/Proxy_server) that proxies requests to the Docker image and provides [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) security. If you are deploying a TAT at a public-facing URL, then you may want to configure it using this basic pattern. Additional details on this topic are outside the scope of this tutorial, and there is plenty of online documentation available on how to do this in general. But if you need help with this aspect of your TAT deployment, you may contact us at help@trustmarkinitiative.org.