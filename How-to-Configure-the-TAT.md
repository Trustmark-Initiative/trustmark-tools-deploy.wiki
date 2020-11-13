### Customizing the TAT configuration within the ``docker-compose.yml`` File

Within the ``docker-compose.yml`` file there are Volumes specified that represent where the data created by the TAT will live.  For some of the Trustmark Tools, these volumes can be ephemeral and only need to exist when the tool is running, but the TAT data likely needs to persist across software versions as the data is meaningful beyond the single software instance.  In order to make this data persistent one needs to map the internal Docker volume to a persistent data source.  There are many ways to do this with docker, but the simplest way and easiest way to do it for small deploys is to simply map the data to the local filesystem.  Here is an example of how to update the Volumes section of the ``docker-compose.yml`` configuration to map the data to the local filesystem in a path of ``/opt/trustmarks/tat/``:

    volumes: 
      - /opt/trustmarks/tat/files:/opt/tat/files
      - /opt/trustmarks/tat/files:/opt/tat/lucene

You also want to update the ``docker-compose.yml`` section for the TAT Database adding a volume mapper:

    volumes:
      - /opt/trustmarks/tat/db:/var/lib/mysql

### Set the Configuration Parameters in Your ``tat_config.properties`` File

Go into your ``trustmark-tools-deploy/tat`` directory and open the ``tat_config.properties`` file in a text editor. This file contains a number of configuration parameters that you can set for your TAT instance, but the following parameters are most important to ensure that your TAT works properly.

* ``tf.base.url`` - This parameter specifies the URL where you intend to host this TAT. By default, it is set to ``http://localhost:8081/tat/``. If you are deploying a TAT for personal use on your workstation or laptop, you can leave it as-is. But if your TAT will reside on a network at a resolvable DNS name, then you must set its URL appropriately via this parameter.

    > **TIP**: If you are deploying to a public network, don't forget to use TLS so your URL would include ``https`` such as ``https://myorg.url/tat/``.

* TBD - These parameters specify ...

    > **TIP**: TBD.

* TBD - ``tf.org.organization`` - This is the tool name that users will see on Web pages and within Web browser window titles when they access this TAT. We recommend that you choose an appropriate name, e.g., "Agency X's TAT" or something similar.

* ``TBD`` - TBD

* ``TBD`` - TBD

* ``TBD`` - TBD


### Edit Your ``Dockerfile`` If Necessary

If you plan to host the TAT at a URL that DOES NOT include the path ``/tat/`` at the end of the URL, then you must update the ``Dockerfile`` to change the path location at which the TAT runs within Docker. If this condition applies to you, then go into your ``trustmark-tools-deploy/tat`` directory and open the file named ``Dockerfile`` in a text editor. Within that file, modify the following four lines so that the path in the ``tf.base.url`` parameter from your ``tat_config.properties`` file matches the sub-directory of ``webapps`` where the tool is posted. By default, all four of these paths are set to ``tat`` as indicated below.

    RUN unzip -d /usr/local/tomcat/webapps/tat /tmp/tat.war
    COPY tat_config.properties /usr/local/tomcat/webapps/tat/WEB-INF/classes
    COPY ./images/banner.png /usr/local/tomcat/webapps/tat/assets/tmi-header-6c6f1a43dfc14aaab266274bdaac780b.png
    COPY ./images/favicon.ico /usr/local/tomcat/webapps/tat/

### Set Your TAT's Custom Banner Image and Favicon if Desired

You may wish to configure your TAT with a custom banner image and/or a custom [Favicon](https://en.wikipedia.org/wiki/Favicon). To do this, go into your ``tat-deploy`` directory, find the ``images`` subdirectory, and replace the files in that directory named ``banner.png`` and/or ``favicon.ico`` with files containing a banner image and/or a Favicon that are suitable for your organization.

> **TIP**: The default ``banner.png`` image has dimensions of 927 pixels (width) by 104 pixels (height). For best results, your custom ``banner.png`` image should have dimensions that are the same as this or very similar to it. In addition, we recommend that your custom ``banner.png`` image should have a white or transparent background.
