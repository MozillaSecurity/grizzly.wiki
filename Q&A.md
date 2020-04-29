**Q:** Can multiple Grizzly instances be run in parallel?  
**A:** Yes, if your Adapter is multi-process safe, Grizzly is too.

**Q:** Firefox crashes immediately on launch. What should I do?  
**A:** Verify that the build works standalone and make sure to use a up-to-date prefs.js. [PrefPicker](https://github.com/MozillaSecurity/prefpicker) can be used to generate prefs.js files for fuzzing.

**Q:** Which OSs are supported?  
**A:** Currently Linux, MacOS and Windows are supported. Android support is under development.

**Q:** Which builds are best for fuzzing?  
**A:** [ASan builds](https://developer.mozilla.org/en-US/docs/Mozilla/Testing/Firefox_and_Address_Sanitizer) are typically the best to start with. They can be found [here](https://firefox-ci-tc.services.mozilla.com/tasks/index/gecko.v2.mozilla-central.latest.firefox/) or use [fuzzfetch](https://github.com/MozillaSecurity/fuzzfetch).

**Q:** Are the Firefox bugs found by Grizzly eligible for a bug bounty?  
**A:** Yes. See the full details [here](https://www.mozilla.org/en-US/security/bug-bounty/).

**Q:** Does Grizzly work with browsers other than Firefox?  
**A:** Grizzly is meant to be browser agnostic. At the moment we only provide a Target to work with Firefox. Adding support for other browsers via a [Target](https://github.com/MozillaSecurity/grizzly/tree/master/grizzly/target) is possible and encouraged.

**Q:** Does Grizzly support tools/fuzzers written in languages other than Python?  
**A:** Yes. See [here](https://github.com/MozillaSecurity/grizzly/wiki/Writing-an-Adapter#advanced-adapter) for an example.