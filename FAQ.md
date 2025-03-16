- <u>What is **BLE Sync Cycle**?</u>

  In its simplest form, **this application makes video playback run faster when you pedal your bike faster, and slows down video playback when you pedal slower**. And, when you stop your bike, video playback pauses.  
>
- <u>How do I use **BLE Sync Cycle**?</u>

  See the [Basic Usage](https://github.com/richbl/go-ble-sync-cycle/wiki/overview) section
>
- <u>How do I configure **BLE Sync Cycle**?</u>

  See the [Editing the TOML File](https://github.com/richbl/go-ble-sync-cycle/wiki/Editing-the-TOML-File) section
>
- <u>Do all Bluetooth devices work with **BLE Sync Cycle**?</u>

  Not necessarily. The Bluetooth package used by **BLE Sync Cycle**, [called Go Bluetooth by TinyGo.org](https://github.com/tinygo-org/bluetooth), is based on the [Bluetooth Low Energy (BLE) standard](https://en.wikipedia.org/wiki/Bluetooth_Low_Energy). Some Bluetooth devices may not be compatible with this protocol.
>
- <u>Can I disable the log messages in **BLE Sync Cycle**?</u>

  Check out the `logging_level` parameter in the `config.toml` file (see the [Editing the TOML File](https://github.com/richbl/go-ble-sync-cycle/wiki/Editing-the-TOML-File) section). This parameter can be set to "debug", "info", "warn", or "error", where "debug" is the most verbose (all log messages displayed), and "error" is least verbose.
>
- <u>My BLE sensor takes a long time to connect, and often times out. What can I do?</u>

  The easiest solution is to just rerun **BLE Sync Cycle**, as that will usually give the BLE sensor enough time to establish a connection. If the issue persists,try increasing the `ble_connect_timeout` parameter in the `config.toml` file (see the [Editing the TOML File](https://github.com/richbl/go-ble-sync-cycle/wiki/Editing-the-TOML-File) section). Different BLE devices have different advertising intervals, so you may need to adjust this value accordingly.
