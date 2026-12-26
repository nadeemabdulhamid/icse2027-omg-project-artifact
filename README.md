# Artifact Repository 

## ICSE SEET 2027 - Paper #94

### Purpose 
This repository provides materials for evaluating the framework presented in:<br> [___Scaffolding Authentic Back-end Web App Projects in Introductory Java using Dependency Injection___](./ICSE-SEET-2027-paper-94.pdf).

The components provided are:

- Source and **JAR library** versions of the framework (`omg-project.jar`)
- Git mirror clone of a repository containing **exemplar code** from lecture presentations and solutions for extension projects (student assignments), each provided as a separate branch corresponding to the modules summarized in **Table 1** and **Figure 2** of the paper.

### Badges Claimed

- **Artifacts Available**: Author-created artifacts relevant to this paper have been placed on a [publicly accessible archival repository](https://doi.org/10.5281/zenodo.25639883). 

- **Artifacts Evaluated - Reusable**: In addition to providing complete source and library versions of exactly the framework described in the associated paper, the container image provides a live and immediately executable environment for exploring its use. An instructor should have all the information and material needed to adopt the approach.

### Provenance 

- Permanent archive link (Zenodo): [https://doi.org/10.5281/zenodo.25639883](https://doi.org/10.5281/zenodo.25639883).
    - Github repo: [Framework library](https://github.com/nadeemabdulhamid/omg-project)
    - Github repo: [Staged module code](https://github.com/nadeemabdulhamid/omg-backend)
- [Exemplar course schedule](https://nadeemabdulhamid.github.io/omg-support-docs/toc): lecture videos presenting every piece of the *staged module code* and assignments (extension tasks) as summarized in Table 1 and Figure 2 of the paper. (This also includes ancillary course activities that are orthogonal to the topic of the paper.)


### Setup (containerized)

#### Software requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/) with extensions:
    - [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
    - [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)

#### Usage

- Create a project folder, e.g. (`omg-backend`).
- Create a `.devcontainer/` subdirectory within the project and save the [`devcontainer.json`](./devcontainer.json) file to it.
- Open the project folder in VS Code. When prompted, build and reopen the folder in the container. (or run the command, *Dev Containers: Reopen in Container*.)

This should present a workspace in VS Code with the following initial directory contents:

```
/data
    - JSON catalog data for the fictitious store

/lib
    - JUnit library JAR
    - OMG project JAR

/src
    - JavaMain.java
      a runnable, skeleton version of the store site
```

- Run the `main` method in `JavaMain`. The terminal window should indicate `Server started on port 8000`. Open [http://localhost:8000/static/](http://localhost:8000/static/) in a browser to view the store site (it will be blank, initially). (If port 8000 is unavailable, the container may map to a different port. Inspect the "Ports" console in VS Code to see the forwarded port number.)

- Explore different stages of the code by switching branches: From the *Source Control* pane, choose `Checkout to...` from the `...` dropdown menu next to *Changes*. Select a branch (again, refer to Table 1 and Figure 2 and corresponding discussion of Section III in the paper) and inspect/run the resulting code changes in the *Explorer* view. (The `main` method relocates to `Main.java`.) Be sure to restart the server after changing branches for updated functionality to be reflected in the browser. 

- For a complete reference implementation, replace the cnotents of `main` with the following:

    ```java
    OMGServer omgServer = new OMGServer();
    OMGStore omgStore = new OMGStore(omgServer);
    omgServer.start();
    ```


### Setup (manual)

This corresponds more closely to an instructor's/student's approach for working with the framework.

#### Software requirements

- Download and install the latest LTS release (currently, JDK 21) from [https://adoptium.net/](https://adoptium.net/).
- Download and install VS Codium (or VS Code): [https://vscodium.com/](https://vscodium.com/)
    - Launch VS Codium/Code. Click on the **Extensions** icon on the left sidebar, search for and install **Extension Pack for Java**.

#### Usage

- Download `omg-backend-repo.git.tar.gz` from [https://doi.org/10.5281/zenodo.25639883](https://doi.org/10.5281/zenodo.25639883).
- Extract the gzipped/tar file, then  `git clone omg-backend-repo.git omg-backend`.
- Open the `omg-backend` folder in VS Codium/Code.
- Create a `lib` directory within it. 
    - Add the [`omg-project.jar`](https://doi.org/10.5281/zenodo.25639883) and JUnit JAR libraries to the `lib/` directory. (Download the latest version of the JUnit JAR library by going to [MVN Repository](https://mvnrepository.com/artifact/org.junit.platform/junit-platform-console-standalone); click the little “jar” button after the “Files” line.

    At this point, the directory contents should be similar to the containerized setup described above. Follow the usage steps above to run the application and switch branches.



