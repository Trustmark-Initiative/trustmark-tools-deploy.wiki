### Set the Configuration Parameters in Your ``tpat_config.properties`` File

Go into your ``trustmark-tools-deploy/tpat`` directory and open the ``tpat_config.properties`` file in a text editor. This file contains a number of configuration parameters that you can set for your TPAT instance, but the following parameters are most important to ensure that your TPAT works properly.

* ``tf.base.url`` - This parameter specifies the URL where you intend to host this TPAT. By default, it is set to ``http://localhost:8080/tpat/``. If you are deploying a TPAT for personal use on your workstation or laptop, you can leave it as-is. But if your TPAT will reside on a network at a resolvable DNS name, then you must set its URL appropriately via this parameter.

    > **TIP**: If you are deploying to a public network, don't forget to use TLS so your URL would include ``https`` such as ``https://myorg.url/tpat/``.

* ``tf.org.username``, ``tf.org.user``, and ``tf.org.pswd`` - These parameters specify the human-readable username (``tf.org.username``), user account name (``tf.org.user``), and password (``tf.org.pswd``) that you will use when logging into the TPAT. The TPAT software only supports one user account – the TPAT administrator – who can create and manage the TPAT's trust policy content. Users other than the administrator can view trust policy content on the TPAT's publicly available Web interface after it has been published.

    > **TIP**: When deploying a TPAT in a private environment that only you can access, your choice of password matters very little. But if you are deploying a TPAT at a publicly accessible URL, then for security reasons, you MUST choose your password carefully. If your password is too short or easily guessable, then your TPAT could be at risk of a security breach.

* ``tf.org.tooltitle`` - This is the tool name that users will see on Web pages and within Web browser window titles when they access this TPAT. We recommend that you choose an appropriate name, e.g., "Agency X's TPAT" or something similar.

* ``org.name`` - This is the name of your organization as it will appear in the trust policy artifacts that you publish.

* ``org.identifier`` = This is the identifier of your organization as it will appear in the trust policy artifacts that you publish. We recommend that your identifier be a URL that is owned by your organization. Note that your organization identifier can, and probably should, be the same URL that you plan to use for this TPAT. I.e., ``org.identifier`` can and should be the same as ``tf.base.url`` in most cases.

* ``org.contact.count``, ``org.contact.1.kind``, ``org.contact.1.responder``, ``org.contact.1.email``, and ``org.contact.1.phone`` - These parameters are used to specify information about the point(s) of contact (POC(s)) that will appear in the trust policy artifacts that you publish, as follows.

  - ``org.contact.count`` is the number of POCs that will appear. In most cases, its value will be ``1`` to indicate one POC. Note that, for each parameter starting with ``org.contact``, you will indicate which POC using a number such as ``org.contact.1``.

  - ``org.contact.<n>.kind`` can be used to indicate that POC number ``<n>`` is the PRIMARY POC for an organization.  This is done by setting ``PRIMARY`` for this value.  Substitute the appropriate POC number for ``<n>`` in each case.

  - ``org.contact.<n>.responder`` indicates the name of the POC for POC number ``<n>``.

  - ``org.contact.<n>.email`` indicates the email address of the POC for POC number ``<n>``.

  - ``org.contact.<n>.phone`` indicates the phone number of the POC for POC number ``<n>``.

* ``defaultVersion`` - This is the default artifact version number that will appear in the trust policy artifacts that you publish. We recommend that you use ``1.0``, but you can choose any value, including non-numeric values. Note that you can override the default artifact version number on a per-artifact basis for each artifact that you publish.

* ``defaultTipNotes`` - This is the default _Notes_ content that will appear in the trust interoperability profile artifacts that you publish. Note that you can override this default content on a per-artifact basis for each artifact that you publish.

* ``defaultTdNotes`` - This is the default _Notes_ content that will appear in the trustmark definition artifacts that you publish. Note that you can override this default content on a per-artifact basis for each artifact that you publish.

* ``defaultIssuanceCriteria`` - This is the default _Issuance Criteria_ that will appear in the trustmark definition artifacts that you publish. Note that you can override this default content on a per-artifact basis for each trustmark definition that you publish. In most cases, we recommend that you set this value to ``yes(ALL)``.

* ``defaultRevocationCriteria`` - This is the default _Revocation Criteria_ that will appear in the trustmark definition artifacts that you publish. Note that you can override this default content on a per-artifact basis for each trustmark definition that you publish.

### Edit Your ``Dockerfile`` If Necessary

If you plan to host the TPAT at a URL that DOES NOT include the path ``/tpat/`` at the end of the URL, then you must update the ``Dockerfile`` to change the path location at which the TPAT runs within Docker. If this condition applies to you, then go into your ``trustmark-tools-deploy/tpat`` directory and open the file named ``Dockerfile`` in a text editor. Within that file, modify the following four lines so that the path in the ``tf.base.url`` parameter from your ``tpat_config.properties`` file matches the sub-directory of ``webapps`` where the tool is posted. By default, all four of these paths are set to ``tpat`` as indicated below.

    RUN unzip -d /usr/local/tomcat/webapps/tpat /tmp/tpat.war
    COPY tpat_config.properties /usr/local/tomcat/webapps/tpat/WEB-INF/classes
    COPY ./images/banner.png /usr/local/tomcat/webapps/tpat/assets/tmi-header-6c6f1a43dfc14aaab266274bdaac780b.png
    COPY ./images/favicon.ico /usr/local/tomcat/webapps/tpat/

### Set Your TPAT's Custom Banner Image and Favicon if Desired

You may wish to configure your TPAT with a custom banner image and/or a custom [Favicon](https://en.wikipedia.org/wiki/Favicon). To do this, go into your ``trustmark-tools-deploy/tpat`` directory, find the ``images`` subdirectory, and replace the files in that directory named ``banner.png`` and/or ``favicon.ico`` with files containing a banner image and/or a Favicon that are suitable for your organization.

> **TIP**: The default ``banner.png`` image has dimensions of 927 pixels (width) by 104 pixels (height). For best results, your custom ``banner.png`` image should have dimensions that are the same as this or very similar to it. In addition, we recommend that your custom ``banner.png`` image should have a white or transparent background.

> **TIP**: When proxied on a server, the ``favicon.ico`` requires additional configuration within the underlying webserver and would likely be shared by all of the Trustmark Tools. 