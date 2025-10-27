# Incompatibilities List

You may find some versions of MacOS Recovery Mode will have some missing or unsupported binaries, making the script unavailable.
We test with as many Mac models as possible to ensure compatibility across any device. Though, here are some known issues with versions we tested with.

| Version | Issue(s) |
| ------------- | ------------- |
| Sequoia Recovery Mode | Broken asr version (622) cannot restore Preboot volume. Missing jq binary. |
| Ventura Recovery Mode  | Missing jq binary. |
| Catalina Recovery Mode | Missing uname command. |
