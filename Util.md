# Util
> 안정성: 2단계 - Stable

`util`모듈은 Node.js의 내부 API를 지원하기 위해서 디자인 되었습니다만 다른 어플리케이션이나 모듈 개발자들에게도 유용합니다.

이 모듈은 이렇게 접근할수 있습니다.

```
const util = require('util');
```

## util.callbackify(original)
_v8.2.0에서 추가됨_

## util.debuglog(section)
_v0.11.3에서 추가됨_

## util.deprecate(function, string)
_v0.8.0에서 추가됨_

## util.format(format[, ...args])

## util.inherits(constructor, superConstructor)

## util.inspect(object[, options])
### Customizing util.inspect colors
### Custom inspection functions on Objects
### util.inspect.custom
### util.inspect.defaultOptions

## util.promisify(original)
### Custom promisified functions
### util.promisify.custom
_v8.0.0에서 추가됨_

## Class: util.TextDecoder
_v8.3.0에서 추가됨_

### WHATWG Supported Encodings
#### Encodings Supported Without ICU
#### Encodings Supported by Default (With ICU)
#### Encodings Requiring Full ICU Data
### new TextDecoder([encoding[, options]])
### textDecoder.decode([input[, options]])
### textDecoder.encoding
### textDecoder.fatal
### textDecoder.ignoreBOM

## Class: util.TextEncoder
### textEncoder.encode([input])
### textDecoder.encoding
