# Current projects:
* MQTT (https://github.com/nightscout/android-uploader/issues/76 and https://github.com/nightscout/cgm-remote-monitor/issues/272)
* Unit tests
 * 	Cgm-remote-monitor (https://github.com/nightscout/cgm-remote-monitor/issues/268)
 * 	Android-uploader (https://github.com/nightscout/android-uploader/issues/75)
 * 	Coverage rates for new and updated code
 * 	Document what unit tests are / how they work / how to do them
* Way to opt in to share data with researchers
 * 	Put preference in now, even before we add the capability (https://github.com/nightscout/android-uploader/issues/73)
* Authorization/authentication (https://github.com/nightscout/cgm-remote-monitor/issues/270)
* Medtronic Uploader (https://github.com/nightscout/android-uploader/issues/77)
* Native Android monitor
 * 	What goes into android-uploader vs. a new monitor app?
* QR code or similar to get connection strings into the uploader (https://github.com/nightscout/android-uploader/issues/74)
* Alarm thresholds (https://github.com/nightscout/cgm-remote-monitor/issues/271)
* Treatment entry apps (Pebble and phone)
* Extend Treatment Entry Form (https://github.com/nightscout/cgm-remote-monitor/pull/291; https://github.com/nightscout/cgm-remote-monitor/pull/228; ...)
* iOS Native Viewer App (https://github.com/nightscout/ios-monitor)
 * 	APNS feasibility, implementation options

# Priorities:
* @bewest: MQTT, Unit tests, Auth, Research opt-in, Alarm thresholds
* @ktind: MQTT, Unit tests, Research opt-in, QR code
* @rnpenguin: MQTT, Native Android monitor app, Unit tests
* @scottleibrand: Medtronic Uploader, Alarm thresholds, Auth, Research opt-in
* @danamlewis: Research opt-in; Auth; treatment entry apps
* @jimsiff: Easier deploy options (Azure and Heroku buttons)
* @trhodeos: MQTT (deltas)
* @jasoncalabrese: Care Portal (extend treatment form, treatment editing), Camping Mode, Android Wear, Alarm thresholds
* @hackingtype1: iOS App

# Backlog:
* Two way texting to nighscout. Cheap phone text: "what is Mark's blood glucose". System "it is 155".  This way families around the world who can't afford a bunch of smart phones with web browsers can use a dumb phone with texting capability to see blood glucose values.  Assigned to the Necroscope. 
* Camping mode
* Notifications (SMS / push)
* Support for Accessibility like JAWS or screen readers. Enable those wit disabilities to use Nightscout,
* On initial startup, go straight to settings / install wizard
* Easier deploy options
 * 	Make sure they are compatible with upgrade & support responsibilities
* Re-organize D3 code to be modular
* Redesign app to be more responsive
* Android uploader graph UI: webview, or something else?
 *  Don’t hide / cut off data.
* Care portal UI
* Custom alarm plugins
* Android wear
* Improved Google Analyitics
* Activity data
* Make nightscout.info install guide printable either via a css style sheet or a wordpress plugin. It is long
  install people should be able to print out a section or the whole thing if needed. Make a print button.
* Clean up old dev-documentation that is floating around (github wiki, github.io page, etc).