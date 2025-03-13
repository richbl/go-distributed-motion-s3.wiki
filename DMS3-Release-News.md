## New for Release 1.4.2

This release makes several minor security, component, and environment updates, including:

- Security update: bump to [golang.org/x/crypto](https://github.com/golang/crypto) package from 0.1.0 to 0.17.0
- A revision to the DMS3 component codebase, moving from [Go 1.17 to Go 1.22](https://go.dev/doc/devel/release#go1.22.0), bringing with this language release update numerous platform performance optimizations and security enhancements
- Minor refactor in the **DMS<sup>3</sup>Dashboard** component to dynamically show operating system (OS) and environment updates in **DMS<sup>3</sup>Clients**. Previously, **DMS<sup>3</sup>Client** OS changes were only updated in the dashboard when a **DMS<sup>3</sup>Client** first came online, or when the **DMS<sup>3</sup>Dashboard** component was restarted
- A refactor to permit better motion detector configuration when using the [Motion](https://motion-project.github.io/) (and more recent [MotionPlus](https://github.com/Motion-Project/motionplus)) applications. It's now easier to configure **DMS<sup>3</sup>** components for use with either motion detector application across different operating systems
- Minor changes to the **DMS<sup>3</sup>Mail** component
    - Changed the subject line in motion surveillance event emails to make it easier to identify the **DMS<sup>3</sup>Client**
    - Changed the list order of information presented in event emails