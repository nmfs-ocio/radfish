---
sidebar_position: 2
---

# Running an Example

RADFish ships with a few [boilerplate examples](../../examples-and-templates#examples). These examples demonstrate core functions identified as critical for NOAA application development. You can use these examples as a reference point to build out your own implementation. Or, they may serve as inspiration for your own designs and best practices.

For instance, there's an example that pulls data from a server and stores it in IndexedDB, so the app keeps working without a network connection. In order to run this example, you can run this command:

`npx @nmfs-ocio/create-radfish-app my-app --example server-sync`

This will copy the `server-sync` example onto your machine and install its dependencies. To run it, use `cd my-app` and then `npm start`.

Feel free to use this code and modify it for your needs!
