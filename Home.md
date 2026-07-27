Welcome to the MLTE wiki!

Most of the MLTE documentation is available in its ReadTheDocs page at https://mlte.readthedocs.io/en/latest/ , and a summary is also available in this repos' [readme](../blob/master/README.md).

Below are some architectural diagrams useful for developers and people deploying MLTE to understand how it works.

This image shows a standard local deployment and usage of MLTE in a single computer.

<img width="800" height="409" alt="MLTE Architecture - Local" src="https://github.com/user-attachments/assets/6e064573-8582-4bf2-8296-80d349ef8d01" />

This image shows one way to do a remote deployment where the MLTE backend and frontend servers are running in a separate server/container than the computer that is using it. Do note that, in this case, the MLTE library is still installed locally.

<img width="821" height="490" alt="MLTE Architecture - Remote" src="https://github.com/user-attachments/assets/cfbaf1f2-ddd3-4180-bfdb-65007926e137" />

A variation of the deployment above, not shown, that would not require locally installing the MLTE library, would be to create a client to access the backend API directly instead.
