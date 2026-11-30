# Frame Timing Studio: server address

`server.json` tells Frame Timing Studio where its server is. The application reads it only if its server cannot be
reached, or once a week.

The file is signed. The application accepts it only with a valid signature and ignores older versions. It contains no
secrets or customer data. Do not edit it: any change makes the signature invalid.
