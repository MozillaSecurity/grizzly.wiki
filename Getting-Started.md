## Prerequisites
Git, Python3 and Pip are required. Python 2 is no longer supported.

## Install & Setup
### Setup working directories
```
CODE=~/code/
mkdir $CODE
mkdir $CODE/browsers
cd $CODE
```
### Download and setup Grizzly
Install from GitHub. This is _recommended_ if you plan to fuzz.
```
git clone https://github.com/MozillaSecurity/grizzly.git
python3 -m pip install -e grizzly --user
```
_- or -_  
Install from PyPI. Simple install, useful if you only plan to use `grizzly.reduce` and `grizzly.replay`.
```
python3 -m pip install grizzly-framework
```
## Get a Firefox build
Download an ASan fuzzing build via [fuzzfetch](//github.com/MozillaSecurity/fuzzfetch/) -  _recommended_.
```
python3 -m pip install fuzzfetch --user
python3 -m fuzzfetch --asan --name firefox --fuzzing -o $CODE/browsers/
```
_- or -_  
Download a build from [Firefox-CI](//firefox-ci-tc.services.mozilla.com/tasks/index/gecko.v2.mozilla-central.latest.firefox) and unpack to `$CODE/browsers/firefox`.  
_- or -_  
[Building Firefox](//firefox-source-docs.mozilla.org/tools/sanitizer/asan.html#what-is-address-sanitizer) is also an option.  
### Custom prefs.js file
This step is optional since Grizzly will automatically generate a pref.js file if one is not provided.

Generate prefs via [prefpicker](//github.com/MozillaSecurity/prefpicker) -  _recommended_.
```
python3 -m pip install prefpicker --user
python3 -m prefpicker browser-fuzzing.yml $CODE/prefs.js
```
_- or -_  
Use your own prefs.js file.
## Running 'no-op' example adapter
```
cd grizzly
python3 -m grizzly $CODE/browsers/firefox/firefox no-op -p $CODE/prefs.js
```
If everything is working correctly Firefox should launch with a single tab (the fuzzing harness) and a second tab should open and close rapidly. The 'no-op' adapter is meant to be an example and does not really do much. Hit `Ctrl+C` to stop Grizzly at any time.

The next step is creating an [adapter](//github.com/MozillaSecurity/grizzly/wiki/Writing-an-Adapter).