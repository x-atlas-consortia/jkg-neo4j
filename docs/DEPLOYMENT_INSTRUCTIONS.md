# JSON Knowledge Graph (JKG) 

# Deploying a Dockerized Distribution of JKG


A _JKG distribution_ is a _containerized_ application based in [Docker](background/index.md/#docker-applications). 

A JKG distribution:
* contains an internal instance of a [neo4j](background/index.md/#neo4j) server
* includes a neo4j graph database that is populated with JKG data

A JKG distribution does not require an installation of neo4j Server on the host machine.

A distribution of JKG is intended to be deployed on a local machine with minimal effort.

# Background information
For a deeper understanding of the components of a JKG distribution, consult the [Background](background/index.md#background-information-for-deployment) page.

---
# Installation Instructions
## Task: Obtain Distribution source (Zip files)
JKG distributions are available as Zip archive files from different locations, including the [UBKG Download Site](https://ubkg-downloads.xconsortia.org/).

JKG distributions that are implementations of UBKG-JKG contain content from the Unified Medical Language System [(UMLS)](https://www.nlm.nih.gov/research/umls/index.html).
Use of the UMLS content in an instance of UBKG-JKG requires an individual UMLS license 
that is part of a [UMLS Technology Services](https://uts.nlm.nih.gov/uts/) (UTS) account. Registering for a UTS account is straightforward and free of charge.

To download a JKG distribution from the UBKG Download Site, provide the **UMLS API Key** that is available from the
**Profile** page of a UTS account.

## Task: Configure the host machine

### OS
JKG distributions have been deployed successfully on Mac and Linux machines, including machines with the following configurations:
* MacBook Pro with Apple M1 Max chipset, MacOs Tahoe or later
* Linux RedHat (versions 8 or higher) virtual machines

Windows deployments of JKG have not been tested and are not supported.

### Memory
The host machine should have at least 32 GB of memory. Without sufficient
working memory, the enviroment will resort to swapping and may even fail with Out of Memory Errors (OOMEs).

### Disk space
The host machine should have sufficient free disk space to contain at least the sum of
* the zipped distribution
* the unzipped distribution

It will also need room for tasks such as swapping.

The files for a JKG distribution can be large. For example, the 2026AB Data Distillery implementation of JKG requires 
* 6 GB zipped 
* 30 GB unzipped

## Task: Install and Configure Docker Desktop
The host machine will need to run [Docker Desktop](background/index.md/#docker-desktop) to manage the JKG Docker application. 
[Installation](https://docs.docker.com/engine/install/) is straightforward.

After installing Docker Desktop, configure Docker resources as follows:

* Start Docker Desktop.
* Select **Settings** from the top menu. 
<img src="images/settings.png" alt="settings">
* From the left menu of the Settings page, select **Resources**.
<img src="images/resources.png" alt="resources">
* In the Resources page, select **Advanced**.
* Use the slider controls to configure resources as follows:
  * **CPU Limit** - maximum allowed
  * **Memory Limit** - 8 GB less than the maximum, which corresponds to the host machine's memory. For example, if the host machine has 32 GB of RAM, set the Docker Desktop Memory Limit to 24 GB. Based on experience with deployments, the minimum Memory Limit is 16 GB.
  * **Swap** - at least 1 GB
  * **Disk Usage Limit** - at least 240 GB if the host machine has a 1 TB hard drive

## Task: Collect distribution configuration information
A JKG distribution involves both [Docker](background/index.md/#docker-applications) and [neo4j](background/index.md/#neo4j). 

The following information will be used to configure distribution components:

### Docker container name 

The JKG Docker [container](background/index.md/#docker-container) must have a unique _name_.

The default name in the [command-line build option](#command-line-option) is **jkg-neo4j**.

### neo4j ports
The JKG neo4j server component uses two _ports_ on the host machine:
  * a _UI port_ exposes the neo4j database for connection via the neo4j Browser web application.
  * a _bolt port_ supports the execution of Cypher queries against the neo4j graph database.

The two ports must be 
* integers
* not being used by other applications. For example, if the host machine also hosts a local install of neo4j server, that server likely uses ports 7474 and 7687. 
* not blocked--e.g., considered unsafe by Google Chrome


The container name and port numbers will appear in the **Containers** page of Docker Desktop. The UI port displays by default; to view the Bolt port, select **Show all ports**.
<img src="images/container_view.png" alt="container">


### neo4j user password
The neo4j Community Edition server hosted by the Docker container supports a single user account with username _neo4j_. 
The user account requires a password.
The password should be:
* alphanumeric
* at least 8 characters long

An example password is __abcd1234__.

### optional read/write 
The read/write state of the neo4j database in the JKG container can be one of the following:
* read-only
* read-write

By default, the read/write state of the neo4j database is "read-only". 
It is recommended that the read/write state be "read-only" unless there are plans for post-build processing--e.g., adding indexes, deleting nodes or relationships, etc.


## Task: Unzip the distribution
The distribution Zip will expand to a directory that contains:
* a Bash Shell script named **build_container.sh**
* a configuration template file named **container.cfg.example**.
* a set of directories named **data**, **import**, and **logs**, comprising the [_external bind mount_](background/index.md/#external-bind-mount) for the JKG Docker container. 

## Task: Build the Docker application from the distribution
There are two ways to build a JKG Docker application from the distribution:
* a **command-line** option, available for both MacOs and Linux deployments
* a **GUI option**, available for MacOs deployments only

### Command-line option
1. Open a Terminal session.
2. Navigate to the unzipped distribution directory--e.g., by using **cd**.
3. Copy the template file **container.cfg.example** to a file named **container.cfg**. 
4. The **container.cfg** file specifies defaults for configuration parameters. The default values can be changed by editing keys in **container.cfg**:
   * container_name
   * ui_port
   * bolt_port
   * neo4j_password
   * read-write
   There may be other keys in the file; these do not need to be modified.
5. Execute the command **./build_container.sh**. 
6. The **build_container** script will:
   * install the JKG Docker [image](background/index.md/#docker-image) on the local machine by pulling the image from [Docker Hub](background/index.md/#docker-hub)
   * build the JKG Docker [container](background/index.md/#docker-container) from the JKG Docker image
   * link the container to the distribution's [external bind mount](background/index.md/#external-bind-mount)
   * configure the ports and password for the JKG neo4j server
   * start the neo4j server inside the Docker container
   * change the read/write state of the neo4j database, if other than the default

The script will write output to the Terminal window as it executes.
Once the script writes the message "Started", the JKG Docker container is ready.

### GUI option

#### Install the JKG Docker image
1. In the leftmost menu of Docker Desktop, select **Images**.
<img src="images/images.png" alt="images">
2. In the **Images** page, select the **Local** tab.
3. In the search box in the middle of the **Local** page, enter **hubmap/jkg-neo4j** and hit Enter.
4. Docker Desktop will pull the JKG [image](background/index.md/#docker-image) from [Docker Hub](background/index.md/#docker-hub).

### Build the JKG Docker container
1. In the Images page, click the Run arrow next to the **hubmap/jkg-neo4j** [image](background/index.md/#docker-image).
2. The **Run a New Container** window appears. Expand the **Optional Settings** dropdown list.
3. Enter the JKG container name.
4. Enter neo4j port values:
   * the neo4j ui port (the box with _:7474/tcp_)
   * the neo4j Bolt port (the box with _:7687/tcp_)
5. In the **Volumes** box, click the ellipsis to find **data** subdirectory of the unzipped distribution directory. (This links the container to the database in the [external bind mount](background/index.md/#external-bind-mount).)
6. In the **Container path** box, enter **/usr/src/app/neo4j/data**. (This is the path in the container to the neo4j server's **data** directory, which is linked to the external bind mount.)
<img src="images/runcontainer.png" alt="run container">
7. In the Environment variables section,
   * Enter a variable named **NEO4J_USER**, with a Value of neo4j.
   * Enter a variable named **NEO4J_PASSWORD**, with a Value that corresponds to the desired password for the neo4j user account.
   * If setting the read/write state of the neo4j database explicitly, enter a variable named **RW_MODE** with the state value (_read-only_ or _read-write_).
8. Click Run. 
9. Docker Desktop will display the **Logs** tab of the **Containers** page and display progress of the container build. When the last log message is **Started**, the JKG container is ready.
<img src="images/buildlog.png" alt="container build log">

## Task: Connect to the JKG neo4j database
To connect to the JKG neo4j database, do one of the following:
* Click the default port displayed by the JKG container in the Containers page.
* Enter http://localhost:<ui_port>/browser/, where **ui_port** corresponds to the UI port for the neo4j server running in the Docker container.

The host machine's default Browser application will open a neo4j Browser window.
<img src="images/neo4jbrowser.png" alt="neo4j Browser">

To connect to the neo4j database,
1. Change the port value in the **Connect URL** from **7687** to the Bolt port value that was specified in the build.
2. Enter neo4j for the **Username**.
3. Enter the password that was specified in the container build.
4. Click **Connect**.

<img src="images/serverconnect.png" alt="server connect">
The Browser will connect to the neo4j server hosted by the JKG container. 

# Building multiple JKG container applications
It is possible to build JKG containers from multiple JKG distributions or multiple containers from the same distribution.
Each container will need:
* UI and Bolt ports
* a unique container name
* its own external bind mount