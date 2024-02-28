# [Jenkins](https://www.jenkins.io/)

[Jenkins](https://www.jenkins.io/) is a widely used open-source automation server that enables continuous integration and continuous delivery (CI/CD) of projects.

CI/CD stands for Continuous Integration/Continuous Delivery (or Continuous Deployment).
* Continuous Integration (CI): It's like constantly checking your homework. Every time you add a piece of code, a system automatically builds and tests it to make sure it plays well with the existing code. Think of it as ensuring that every ingredient you add to a recipe blends smoothly with the rest.

* Continuous Delivery/Deployment (CD): Once your code passes all the tests, this part kicks in. Continuous Delivery means your code is always ready to be deployed but requires a manual trigger to release it. Continuous Deployment takes it a step further by automatically releasing your code into production after it passes all the tests, making sure it's always fresh and up-to-date.

In simple terms, CI/CD helps teams deliver high-quality code faster and more reliably by automating the process of building, testing, and releasing software.

- Our Jenkins server is hosted at ISEL, running jobs and managing users for each group.
- Every 3 hours, the server performs a fetch and Gradle build of the repositories.
- You can access the Jenkins UI by connecting to the [ISEL VPN](https://www.net.ipl.pt/vpn/intra) and visiting [http://10.62.73.55:8080](http://10.62.73.55:8080).
- To log in, use the username format `2324-2-LEIC42D-GXX`, where XX represents your group number (e.g., for group 3 of LEIC41D, `2324-2-LEIC41D-G03`). The password is `1234`.
- Each group has access to their job, where they can view build logs, check build status, and inspect errors if the build fails.
- Groups also have the option to force a build.

Remember:

- You can test the build locally by executing `gradle build`.
- Most failures are due to poorly formatted code (linting) or errors in tests (Jenkins isn't configured for tests accessing the PostgreSQL database, so database accesses will always fail).