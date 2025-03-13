**DMS<sup>3</sup>** is patterned after a [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model "client server model"), where the **DMS<sup>3</sup>Server** component is centrally responsible for the logic of enabling/disabling the video surveillance system, while each participating smart device client (SDC), through the use of the **DMS<sup>3</sup>Client** component, is responsible for starting/stopping the locally-installed motion detection application. For "less smart" device clients (LSDCs), the processing of video stream data is passed over the wire to the server for processing and eventual system response and/or user notification.

<p align="center">
  <img src="https://user-images.githubusercontent.com/10182110/150858539-e67fdf19-7ab8-4c82-9c86-08afbd7c64e5.png" alt="DMS3 Topology">
</p>

> If you appreciate **isometric drawings**, please check out our **Isometric-Icons project**, [located here](https://github.com/richbl/isometric-icons).

In the example above, one IP camera device, one IoT SBC device (a Raspberry Pi), and one webcam device are managed through the **DMS<sup>3</sup>Server** component (using the [TCP protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol "TCP protocol")). The **DMS<sup>3</sup>Server** determines when to enable/disable the surveillance system, and notifies each participating device client running their own local instance of the **DMS<sup>3</sup>Client** component. Since the Raspberry Pi can be configured to run a local instance of a motion detection application, actual video stream processing, imaging, and eventual reporting is all done locally, greatly limiting network congestion.

The webcam device and the IP camera device--both less smart device clients (LSDCs), incapable of on-board stream processing--must pass raw stream data along to a device proxy running a **DMS<sup>3</sup>Client** component, which then applies motion detection processing on the incoming video streams.
