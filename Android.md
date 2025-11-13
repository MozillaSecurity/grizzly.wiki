**Android support is still a work in progress. Work to improve the user experience is ongoing.**

We use `fxpoppet-emulator` to manage the emulator and `fxpoppet` to interact with Android devices.
Currently only Linux is officially supported. The emulator and tools will be automatically downloaded
and installed to `~/Android`.


Download and launch the emulator:
    
    fxpoppet-emulator

Install APK and prepare device:

    fxpoppet --prep <apk>

Run test case:

    grizzly-replay <gv-apk> <testcase> --platform firefox-android --no-harness --timeout 10 --repeat 10 -o .

When complete you can remove the `Android` directory from your user directory if you no longer require the emulator or tools.
