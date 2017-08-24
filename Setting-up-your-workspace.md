# Workspace requirements for Development

* Install SBT

# Workspace requirements for Releasing

* Make sure you have GPG
* Make sure you have a GPG Key pair
* Make sure the public key is published to keyservers
* Make sure your Sonatype credentials are stored in `~/.sbt/0.13/sonatype.sbt`
* Make sure your keyring is available in `~/.sbt/gpg/`

Resources:
* [Sonatype - Working with signatures](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
* [GPG Handbook](https://www.gnupg.org/gph/en/manual/book1.html)
* [SBT-PGP Plugin Usage](http://www.scala-sbt.org/sbt-pgp/usage.html)

Quick tip:
* `gpg --armor --export > pubring.asc` exports public key
* `gpg --armor --export-secret-keys > secring.asc` exports secret key