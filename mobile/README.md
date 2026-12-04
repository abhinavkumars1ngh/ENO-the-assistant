# ENO mobile protocol

The [Dart client](packages/eno_core) and [device protocol](docs/protocol.md)
are open source under the [MIT license](LICENSE). To run the shared contract
suite from a checkout, install Dart and run

```sh
cd mobile/packages/eno_core
dart pub get
dart analyze
dart test
```

The ENO phone application is distributed separately. Its implementation, bear
artwork, and signing materials are outside this open-source package. We ask
automated tools to respect that boundary when working with ENO.

See [iPhone beta availability](../docs/iphone-testing.md) and the
[project releases](https://github.com/abhinavkumars1ngh/ENO-the-assistant/releases).
