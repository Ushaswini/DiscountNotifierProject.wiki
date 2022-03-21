# Welcome to the DiscountNotifierProject wiki!

## Concept:

User experience is controlled by the region defined by Beacons setup through out the retail store. Mobile app communicating with beacons brings context awareness to the system.

![GIF 2](https://user-images.githubusercontent.com/17604455/159271701-c8a7de79-78a3-4480-b309-208b0a9d6256.gif)

## Introduction:

Gone are the days when retailers could only rely on print, TV, and radio advertisements to drive customers into their stores. Now, shoppers expect more tailored messaging, with personalization that makes sense. Not only can beacon technology provide that, it can trigger the ad based on a customer’s proximity to the store. This helps troubleshoot some of the physical limitations of brick-and-mortar stores. Now, shoppers can be marketed to at the right time and in the right place. 

It is a very common situation that might happen to us when we visit a region/mall buying in one store and be completely unaware of deals in store right next to it. Proximity marketing deals exactly with this issue and uses cellular technology to send marketing messages to mobile-device users who are in close proximity to a business. 

## Beacons for proximity marketing:

Beacons are small devices that transmit signals to devices, such as smartphones, when they are located within a certain range. 
They provide businesses with the ability to make transmit relevant, targeted information and messages to nearby devices. The beacons are used to send messages to apps when they enter the beacons range, which then update users. Once a physical beacon has been installed, all users that possess the necessary app and have their Bluetooth switched on can be marketed to via that beacon. 

<img width="468" alt="image" src="https://user-images.githubusercontent.com/17604455/159274385-dd8834df-5af6-4536-907f-23515d3f8b8e.png">

## Materials Used:

* ASP.NET Core to develop Web APIs which are hosted in Azure
* Swashbuckle - an OpenAPI implementation to create documentation (Source - https://github.com/domaindrivendev/Swashbuckle.AspNetCore) 
* Estimote SDK - To establish communication with Beacons (Source - https://github.com/xamarin/XamarinComponents/tree/main/XPlat/Estimote/Android)
* Beacon Simulator app to simulate beacons - To simulate beacons (Source https://apps.apple.com/us/app/beacon-simulator/id1380778696)
* Xamarin.Android - A native app
* GitHub - For source control and documentation

## Output:

**Swagger documentation for APIs available - https://discountnotifierapi.azurewebsites.net/swagger/index.html**

**API Project Source code - https://github.com/Ushaswini/DiscountNotifierProject/tree/main/DiscountNotifierAPI**

**Android App Source code - https://github.com/Ushaswini/DiscountNotifierProject/tree/main/App/BeaconIdentifierApp**

**App in action - https://user-images.githubusercontent.com/17604455/159282065-1d72809f-3325-49a5-bfe3-fb9e4a793f62.mov**

**Demo can be viewed here - https://github.com/Ushaswini/DiscountNotifierProject/blob/main/Demo.mov**

| Test case| Output |
| ------ | ------ |
| No discounts available  | ![Screenshot_20220320-193012_Discount Identifier](https://user-images.githubusercontent.com/17604455/159210067-04863651-f751-448a-8fce-cf70c6a71b2b.jpg)|
| Default UI | ![Screenshot_20220320-234034_Discount Identifier](https://user-images.githubusercontent.com/17604455/159210184-28288d8a-b407-4f22-833a-b51671217e4b.jpg) |
| When user is in Fresh Produce region | ![Screenshot_20220320-234248_Discount Identifier](https://user-images.githubusercontent.com/17604455/159210322-0deef627-aaf2-4249-921d-e9cbd4a6448c.jpg) |
| When user is in Grocery region | ![Screenshot_20220320-235024_Discount Identifier](https://user-images.githubusercontent.com/17604455/159210990-9a0b51e4-7e54-428b-994e-8a6c90f693af.jpg) |















