# Location Mode

In `Settings -> Security & location -> Location -> Mode`

|Mode|Sensors|
|--|--|
|Device only|Enable GPS only|
|Battery saving|Enable WiFi, Bluetooth, or mobile network|
|High accuracy|Device only + Battery saving|

# Fused Location Provider

[FusedLocationProviderClient](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient.html) extends [GoogleApi](https://developers.google.com/android/reference/com/google/android/gms/common/api/GoogleApi.html) and leverages Google Play services to get location information.

> If the client isn't connected to Google Play services and the request times out, null is returned.

## Can It Get Location in Device Only Mode?

It seems that fused location provider API (deprecated by fused location provider client) fails to work w/o Internet:

  * [Using Google play service can i get latest location in offline mode (FusedLocationProviderApi)](https://stackoverflow.com/questions/41157710/using-google-play-service-can-i-get-latest-location-in-offline-mode-fusedlocat)  (StackOverflow)
  * [FusedLocationProviderApi doesn't work without network location provider: use SettingsApi for checking and setting up user's configuration](https://coderwall.com/p/zvmefa/fusedlocationproviderapi-doesn-t-work-without-network-location-provider-use-settingsapi-for-checking-and-setting-up-user-s-configuration)

However, location should be available if mobile is in the Device only mode (GPS-enabled):

  * [Fetch offline location using FusedLocationApi](https://stackoverflow.com/questions/34876349/fetch-offline-location-using-fusedlocationapi/34878867#34878867)
  * [mFusedLocationClient return null (Case : Device offline with GPS on)](https://stackoverflow.com/questions/47755739/mfusedlocationclient-return-null-case-device-offline-with-gps-on)

If the answer is NO, one of the solutions is to use `android.location.Location.get{Latitude,Longitude}`

  * [GPSTracker in ProofMode](https://github.com/guardianproject/proofmode/blob/master/android-libproofmode/src/main/java/org/witness/proofmode/util/GPSTracker.java)
  * [Getting location offline](https://stackoverflow.com/questions/46906017/getting-location-offline)