This is a general overview of the design of the frontend.

## Goals

We run the experiments from the control computer which talks to various backends mainly via network communication. This is very flexible but can be a little tricky when doing simple tasks like changing a single value. OTOH, the old web frontend can be access fairly easily from different devices but requires the device to be on the internal network and also only works for the FPGA backend. The goal for the new web frontend is therefore to combine the advantage of the two approaches and to make it easier to control all the devices from inside and also outside the lab. The requirements for the new frontends includes,

1. Web based and mobile aware

    This should make it easy for people working in the lab to control all the channels from their phones.

2. Accessible from outside the lab

    This should make it much more convenient to check and change values from outside the lab. For security reason, accessing the frontend from outside the lab will require logging in.

3. Works for more than just the FPGA backend

    We should be able to connect to different backends using a similar protocol with how the main control computer talks to each backends. Some changes/additions to the protocol might be necessary in order to display the current status of each backends. This also means that this web server doesn't have to and shouldn't be running on the FPGA board. Instead, we can run it on a separate linux server in the lab.

4. Allow setting value in an overwrite and non-overwrite way more consistently

    Currently the DDS channels can only be changed from the web interface without overwrite and the TTL channels can only be changed by overwriting the values. (Overwrite means it'll ignore the values from the sequence). We often find it useful if we could overwrite a DDS channel or set a TTL channel without overwriting it. This would both be a frontend and a backend feature (i.e. the backend protocol may need some upgrade to support this).

5. Allow connecting to devices for more than one experiments

    Out of necessity, 1.5 and 1.0 uses the same public address so it'll be more convinient if we could use the same website to control both experiments.

6. Custom user settings

    From the previous requirement, each user should be able to customize their default experiment/pages etc.

7. More customizable UI

    When doing certain tasks, it is often necessary to change a few channels repeatedly. These channel may not be of the same type and they may not be close to each other in the numbering. It'll be more convenient if the user can construct a custom UI so that only the necessary channels for a certain task are shown. This customized UI should be savable and could be both user specific or being shared between users/groups.

