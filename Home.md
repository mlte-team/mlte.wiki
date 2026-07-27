Welcome to the MLTE wiki!

Most of the MLTE documentation is available in its ReadTheDocs page at https://mlte.readthedocs.io/en/latest/ , and a summary is also available in this repos' [readme](../blob/master/README.md).

Below are some architectural diagrams useful for developers and people deploying MLTE to understand how it works.

The image below shows a standard local deployment and usage of MLTE in a single computer.

<img width="800" height="409" alt="MLTE Architecture - Local" src="https://github.com/user-attachments/assets/bc8fb37f-d360-4f24-b1ec-c78669b9947e" />


The image below shows one way to do a remote deployment where the MLTE backend and frontend servers are running in a separate server/container than the computer that is using it. Do note that, in this case, the MLTE library is still installed locally. Note that for the Frontend to reach the Backend in this setup, the Frontend Server has to be built with the proper env var pointing at the externally available address of the Backend Server. This is more easily done when the Frontend and Backend servers are deployed as containers.

<img width="821" height="490" alt="MLTE Architecture - Remote" src="https://github.com/user-attachments/assets/8c36b2f5-4770-48f0-906c-f9805730eb11" />

A variation of the deployment above, not shown, that would not require locally installing the MLTE library, would be to create a client to access the backend API directly instead.
