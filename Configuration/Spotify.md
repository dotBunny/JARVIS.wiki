
# [Spotify]
| Option        | Description  | Type  | Example  |
| :------------ |:-------------| :-----| :------- |
| `Enabled` | Should JARVIS attempt connections to Spotify; do you want to use the Spotify module? | _boolean_ | `true` |
| `Output` | Should data files for Spotify be output to the `OutputPath` | _boolean_ | `true` |
| `AutoLogin` | Attempt to automate the login process by automatically opening a browser tab during the authentication process. We'd close it too but that is not allowed. | _boolean_ | `true` |
| `PollingFrequency` | How often should Spotify be polled for new information on what's playing/happening. Current recommendation is to keep this at every 5 seconds. | _string_ | `"5s"` |
| `ClientID` | The `ClientID` can be found on your [Spotify Developer](https://developer.spotify.com/my-applications/#!/applications) page for the app; you most likely will need to create an app first to find it. | _string_ | `"7d90d691a1194380a3704dfb818x8cb1"` |
| `ClientSecret` | Same idea as the `ClientID`, it can be found in the same spot, right underneath. | _string_ | `"520dab945cbd4d738df58a124826a91c"` |
| `Callback` | This is the endpoint of the listen server that will take the response from Spotify during the login process. You **must** add the full path (http://localhost:8080/callbackSpotify) on your Spotify developer page to the _Redirect URIs_ section. | _string_ | `"/callbackSpotify"` |
| `TruncateTrackLength` | The character length at which the combined artist and track name will be truncated | _integer_ | `85` |
| `TruncateTrackRunes` | The characters to append when truncating with the `TruncateTrackLength`| _string_ | `"..."` |