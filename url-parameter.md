### URL parameter

|Name             |Value                      | Default  |Meaning | Optional |
|     :---:       |            :---:          |  :---:   |   :---:    |  :---:    |
| locationId      | valid LocationId          | 77783    | The LocationId with which the CWL is to be initialized.     |
| tappId          | valid TappId              | -2       | The TappId of the Tapp to be called. Attention: Tapp must be set to Location.      |
| navigation      | 1 = show, 0 = hide        | 0        | Displays a navigation that allows it to switch between the chaynsId tapps. | x |
| accesstoken     | TobitAccessToken          | -        | Enables the user to login directly (LocationId is taken over from the AccessToken).  | x |
| debug           | 1, 0                      | 0        | Enables Debug features.   | x |
| logLevel        | NONE=0, ERROR=1, WARN=2, INFO=3, DEBUG=4       | 1  | Sets the logLevel of the consoleLogger.   | x |
| login           | 'dev', 'qa', 'live'       | 'live'   | Allows to switch the LoginTapp Version. | x |
| forcelogin      | 1, 0                      | 0        | Shows login even if a user is logged in. | x |
| backgroundColor | HexColor without '#'      | -        | Sets the backgroundColor around the tapp. | x |

If the LocationId or the TappId are missing the CWL reloads with the missing URL Parameters.