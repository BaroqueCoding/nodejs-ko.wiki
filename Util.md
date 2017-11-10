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
* `object` <any> 자바스크립트 원시값 또는 Object.
* `options` <Object>
    * `showHidden` <boolean> `true`일 경우 `object`의 열거불가능한 Symbol들과 속성들이 결과에 포함될 것입니다. 기본값은 `false`입니다. If `true`, the `object`'s non-enumerable symbols and properties will be included in the formatted result. Defaults to `false`.
    * `depth` <number> `object`를 포맷하는 중에 몇번이나 재귀실행 할 것이지를 명시합니다. 이 옵션은 크고 복잡한 objects를 검사하는데 유용합니다. 기본값은 2이고 무기한으로 설정하려면 `null`로 세팅하면 됩니다.
    * `colors` <boolean> `true`일 경우 ANSI 컬러 코드에 따라 출력글자의 색이 바뀝니다. 기본값은 `false`고 색은 조정가능합니다. util.inspect colors에서 자세히 볼 수 있습니다.
    * `customInspect` <boolean> If `false`, then custom `inspect(depth, opts)` functions exported on the `object` being inspected will not be called. Defaults to `true`.
    * `showProxy` <boolean> If `true`, then objects and functions that are `Proxy` objects will be introspected to show their `target` and `handler` objects. Defaults to `false`.
    * `maxArrayLength` <number> Specifies the maximum number of array and `TypedArray` elements to include when formatting. Defaults to `100`. Set to `null` to show all array elements. Set to `0` or negative to show no array elements.
    * `breakLength` <number> The length at which an object's keys are split across multiple lines. Set to `Infinity` to format an object as a single line. Defaults to 60 for legacy compatibility.

The `util.inspect()` method returns a string representation of `object` that is primarily useful for debugging. Additional `options` may be passed that alter certain aspects of the formatted string.

The following example inspects all properties of the util object:

```
const util = require('util');

console.log(util.inspect(util, { showHidden: true, depth: null }));
```

Values may supply their own custom `inspect(depth, opts)` functions, when called these receive the current `depth` in the recursive inspection, as well as the options object passed to `util.inspect()`.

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
