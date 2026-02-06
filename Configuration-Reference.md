# Configuration Reference
> Detailed reference for `giveaway_config.json` settings.

## GlobalSettings
| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **EnableSecurityToasts** | `bool` | `true` | Enable toast notifications for security events. |
| **LogToStreamerBot** | `bool` | `true` | Whether to output logs to Streamer.bot's internal log. |
| **ExposeVariables** | `bool?` | `null` | Globally control variable exposure override. Null means defer to Profile setting. |
| **Giveaway Global WheelApiKey** | `string` | *(Empty)* | **Modern**: Directly set this Global Variable in Streamer.bot to your API Key. |
| **WheelApiKeyVar** | `string` | `"Wheel Of Names Api Key"` | **Legacy**: The name of the global variable storing the Wheel of Names API Key. |
| **EncryptionSalt** | `string` | `null` | Salt used for encrypting secrets. Auto-generated. |
| **LogRetentionDays** | `int` | `90` | Number of days to retain log files. |
| **LogSizeCapMB** | `int` | `100` | Maximum total size of the logs directory in MB. |
| **LogMaxFileSizeMB** | `int` | `10` | Maximum size of a single log file in MB before rotation. |
| **RunMode** | `string` | `"Mirror"` | Controls how configuration is stored and synchronized. Options: FileSystem, GlobalVar, ReadOnlyVar, Mirror. |
| **LogLevel** | `string` | `"INFO"` | Minimum log level to record. |
| **FallbackPlatform** | `string` | `"Twitch"` | Platform to send messages to if no active stream is detected. |
| **EnabledPlatforms** | `List<string>` | `(Complex Object)` | List of platforms to support (Twitch, YouTube, Kick). |
| **Language** | `string` | `"en-US"` | Language code for localization. |
| **CustomStrings** | `string>` | `(Complex Object)` | Custom string overrides for localization. |
| **ImportGlobals** | `string>` | `(Complex Object)` | Global variables imported from Streamer.bot. |
| **StatePersistenceMode** | `string` | `"Both"` | Where to store active giveaway state (entries, etc.). Options: File, GlobalVar, Both. |
| **StateSyncIntervalSeconds** | `int` | `30` | Interval in seconds for flushing state to storage. |
| **ConfigReloadIntervalSeconds** | `int` | `5` | Interval for checking config file updates. |
| **MessageIdCacheTtlMinutes** | `int` | `5` | Time to live for message ID cache. |
| **MessageIdCleanupIntervalMs** | `int` | `60000` | Interval for cleaning up old message IDs. |
| **ApiKeyValidationCacheMinutes** | `int` | `30` | How long to cache API key validation results. |
| **MinUsernameEntropy** | `double` | `2.5` | Minimum entropy for username validation. |
| **LogPruneProbability** | `int` | `100` | Probability (1/N) of running log pruning on a log call. |
| **ConfigBackupCount** | `int` | `10` | Number of config backups to keep. |
| **RegexTimeoutMs** | `int` | `100` | Timeout for regex operations in ms. |
| **HttpClientTimeoutSeconds** | `int` | `30` | Timeout for HTTP requests in seconds. |
| **SpamWindowSeconds** | `int` | `60` | Window size for spam detection in seconds. |

## GiveawayProfileConfig
| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **RequireFollower** | `bool` | `false` | Require user to be a follower to enter. |
| **RequireSubscriber** | `bool` | `false` | Require user to be a subscriber to enter. |
| **MaxEntriesPerMinute** | `int` | `45` | Maximum entries accepted per minute across all users. |
| **EnableWheel** | `bool` | `false` | Enable Wheel of Names integration. |
| **EnableObs** | `bool` | `false` | Enable OBS Browser Source control. |
| **ObsScene** | `string` | `"Giveaway"` | OBS Scene name for the wheel source. |
| **ObsSource** | `string` | `"WheelSource"` | OBS Browser Source name to update with wheel URL. |
| **ExposeVariables** | `bool` | `false` | Expose profile state to global variables. |
| **DumpFormat** | `DumpFormat` | `DumpFormat.TXT` | Format for entry and winner dump files. |
| **WheelSettings** | `WheelConfig` | `(Complex Object)` | Settings for the Wheel of Names display. |
| **DumpEntriesOnEnd** | `bool` | `true` | Dump all entries to a file when the giveaway ends. |
| **DumpEntriesOnEntry** | `bool` | `false` | Write entries to file in real-time (batched). |
| **DumpEntriesOnEntryThrottleSeconds** | `int` | `10` | Throttle interval for real-time entry dumps. |
| **DumpWinnersOnDraw** | `bool` | `true` | Dump winner details to file on draw. |
| **SubLuckMultiplier** | `decimal` | `2.0m` | Ticket multiplier for subscribers. |
| **UsernameRegex** | `string` | `null` | Regex pattern to validate usernames. |
| **MinAccountAgeDays** | `int` | `180` | Minimum account age in days to allow entry. |
| **EnableEntropyCheck** | `bool` | `true` | Enable username entropy check for spam detection. |
| **GameFilter** | `string` | `null` | Preset game filter (e.g., 'GW2') to apply specific validation rules. |
| **RedemptionCooldownMinutes** | `int` | `0` | Cooldown in minutes for user redemptions. |
| **AllowedExternalBots** | `List<string>` | `(Complex Object)` | List of external bot usernames allowed to trigger events. |
| **ExternalListeners** | `List<BotListenerRule>` | `(Complex Object)` | Rules for listening to external bot messages. |
| **ToastNotifications** | `bool>` | `(Complex Object)` | Toast notification settings per event type. |
| **WinChance** | `double` | `1.0` | Probability (0.0-1.0) that any entry is accepted. |
| **Messages** | `string>` | `(Complex Object)` | Custom message overrides. |
| **TimerDuration** | `string` | `null` | Duration string for auto-closing giveaways. |
