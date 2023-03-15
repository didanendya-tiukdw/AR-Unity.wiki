# Persiapan

### Install Unity HUB
Unity Hub adalah aplikasi desktop yang berfungsi sebagai portal ke banyak sumber daya pengembang mungkin perlu menggunakan Unity dalam alur kerja. Untuk saat ini, kita akan menggunakan menu **Installs** untuk menginstal versi **Unity Editor**. Kemudian, kita akan menggunakan menu **Projects** untuk membuat
dan kelola proyek Unity. Untuk melakukannya, ikuti langkah-langkah berikut:

1. Silakan unduh dan instal program Unity Hub dari https://unity3d.com/get-unity/download. Secara umum, Unity Hub akan digunakan untuk instal versi Unity daripada mengunduh penginstal versi Unity secara langsung.

### Install Editor Unity

### Project for AR Development
When you develop and build a project for augmented reality, Unity needs to know the device and platform you are targeting. This is a multi-step process that includes adding the device plugin to your project and setting the target platform in Build Settings. We'll address the device plugins now and Build Settings later in this chapter. The following diagram shows the Unity XR technology architecture. As you can see, at the bottom of the stack is the various AR (and VR) provider plugins:

![The Unity XR tech stack](https://docs.unity3d.com/uploads/Main/unity-xr-tech-stack.png)

At the bottom of the stack are XR Plugins, separate provider packages that implement a software interface to a specific device. Plugins allow Unity to talk with a device by connecting the Unity XR subsystems with an operating system and runtime API. Ordinarily, you will not be using a plugin directly but a higher-level toolkit instead, such as AR Foundation (which we will install in the next section). Some plugins are provided and maintained by Unity Technologies; others are vendor-supported third-party plugins.

In the preceding diagram, at the top of the plugins are XR Subsystems, which form XR Plugin Framework. This abstract set features into separate APIs. When an application is running, it can query the capabilities of the current runtime device and enable or disable sets of features in the app accordingly. Atop XR Subsystems is the AR Foundation toolkit (and XR Interaction Toolkit), which provides the main AR API for your Unity