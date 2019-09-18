1) show laser channels

`./beam-wallet-masternet laser --list`

2) wait incoming laser connection (will generate address)

`./beam-wallet-masternet laser --wait_incoming --a_my <amount in beam> --lfee <amount in groth> --laser_lock_time <blocks count before can close>`

Example:

`./beam-wallet-masternet laser --wait_incoming --a_my 1.1 --lfee 100 --laser_lock_time 10`

3) connect with laser

`./beam-wallet-masternet laser --open --laser_target <address> --a_my <amount in beam> --a_trg <amount in beam> --lfee <amount in groth> --laser_lock_time <blocks count before can close>`

Example:

`./beam-wallet-masternet laser --open --laser_target 334955646680db887349e0922cbc32e03fd897dd66ea1842bc2bddb2d04f8317d55--a_my 0.9 --a_trg 1.1 --lfee 100 --laser_lock_time 10`

4) serve laser channels

`./beam-wallet-masternet laser --serve [channel id 1,channel id 2, ... channel id N]`

Example:

`./beam-wallet-masternet laser --serve`
`./beam-wallet-masternet laser --serve 4bd5ee31b264f6102709dc145cf37b55`
`./beam-wallet-masternet laser --serve 4bd5ee31b264f6102709dc145cf37b55,73e5af986eb3ea165f71bbb54ebfad37`

5) transfer coins

`./beam-wallet-masternet laser --transfer --a_my <amount in beam> --channel <channel id> [--graceful_close]`

Example:

`./beam-wallet-masternet laser --transfer --a_my 0.1 --channel 4bd5ee31b264f6102709dc145cf37b55 --graceful_close`
`./beam-wallet-masternet laser --transfer --a_my 0.1 --channel 4bd5ee31b264f6102709dc145cf37b55`

6) close laser channels

`./beam-wallet-masternet laser --close <channel id 1,channel id 2, ... channel id N>`

Example:

`./beam-wallet-masternet laser --close 4bd5ee31b264f6102709dc145cf37b55`
`./beam-wallet-masternet laser --close 4bd5ee31b264f6102709dc145cf37b55,73e5af986eb3ea165f71bbb54ebfad37`

7) delete laser channels

`./beam-wallet-masternet laser --delete <channel id 1,channel id 2, ... channel id N>`

Example:

`./beam-wallet-masternet laser --delete 4bd5ee31b264f6102709dc145cf37b55`
`./beam-wallet-masternet laser --delete 4bd5ee31b264f6102709dc145cf37b55,73e5af986eb3ea165f71bbb54ebfad37`