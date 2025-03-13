This document describes how to compile and install the **Distributed Motion Surveillance Security System (DMS<sup>3</sup>)** from the **DMS<sup>3</sup>** project sources.

These are the steps needed to install the various components of the **DMS<sup>3</sup>** project:

1. Download the **DMS<sup>3</sup>** sources from this project
2. Compile the sources into **DMS<sup>3</sup>** component executables
3. Configure each of the **DMS<sup>3</sup>** component executables
4. Install the **DMS<sup>3</sup>** components on all participating hardware devices
5. Run the **DMS<sup>3</sup>** components
6. Optional: configuration testing & troubleshooting

Since **DMS<sup>3</sup>** is a distributed security system, components are installed on a single server and at any number of participating device clients, referred to as a smart device client (SDC). SDCs are typically smaller IoT devices and single-board computers (SBCs), such as a Raspberry Pi.

The table below provides an overview of where **DMS<sup>3</sup>** components will be installed:

| Component                    | Hardware                                                                                 | Required?                                                                                                                                                                                                                        |
| :--------------------------- | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DMS<sup>3</sup>Server**    | Server (*e.g.*, headless server or desktop PC)                                           | Yes                                                                                                                                                                                                                              |
| **DMS<sup>3</sup>Client**    | Smart device client (SDC), such as a Raspberry Pi or similar single-board computer (SBC) | Yes, at least one, but multiple clients can be installed                                                                                                                                                                                           |
| **DMS<sup>3</sup>Libs**      | Server, SDCs                                                                             | Yes                                                                                                                                                                                                                              |
| **DMS<sup>3</sup>Dashboard** | Server, SDCs                                                                             | Yes (can be disabled)                                                                                                                                                                                                            |
| **DMS<sup>3</sup>Mail**      | SDCs                                                                                     | Optional. If using the [Motion](https://motion-project.github.io/) motion detection application, the **DMS<sup>3</sup>Mail** component can be installed on the SDC to manage real-time email notification of surveillance events |
| **DMS<sup>3</sup>Build** | Local build machine                                                                             | Optional. This component is used to automatically redistribute **DMS<sup>3** components across a network, and resides only on the build machine (the computer where project source files are downloaded and compiled into components). If this component is not used, **DMS<sup>3** components can be configured and distributed manually                                                                                                                                                                                                       |
