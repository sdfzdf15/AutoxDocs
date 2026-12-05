# OCR文档
>稳定性: 
>
> 实验性的函数、模块或特性，
> 在未来的更新中可能会更改或移除。应该谨慎使用这些函数或模块，或者仅用作临时或试验用途。
# Paddle OCR
**5.6.1 新增**，**6.6.0 升级至 PP-OCRv5 / NCNN 推理引擎**
基于百度飞桨 PP-OCRv5 模型的文字识别

## paddle.ocr(img, path)
- `img` {Image} 图片
- `path` {String} 自定义模型路径，必须是绝对路径
- `return` {Array}

使用自定义模型进行文字识别
```js
// files.path() 将相对路径转为绝对路径
let myModelPath = files.path("./models");
let result = paddle.ocr(img, myModelPath)
```

## paddle.ocr(img[, cpuThreadNum][, useSlim])
- `img` {Image} 图片
- `cpuThreadNum` {Number} 识别使用的 CPU 核心数量，默认 `0`（由引擎自动决定）
- `useSlim` {Boolean} 识别输入尺寸，可选值：
  - `true` 输入尺寸 320，速度更快，**默认** 
  - `false` 输入尺寸 512，精度更高 
- `return` {Array}

> 6.6.0 起模型统一为 `ocr_v5_for_cpu`，`useSlim` 仅切换输入尺寸（320 / 512），不再切换模型目录。

高精度识别，返回值包含坐标、置信度、耗时
```js
let res = paddle.ocr(img);
toastLog(JSON.stringify(res))
```
返回值示例
```json
[{
	"bounds": {
		"bottom": 535,
		"left": 348,
		"right": 631,
		"top": 384
	},
	"confidence": 0.9808736,
	"inferenceTime": 188.0,
	"preprocessTime": 53.0,
	"text": "约定"
}]
```
> `words` 字段已废弃（6.6.0 起），请改用 `text`；为兼容旧脚本仍保留 `words`，其值等于 `text`。

## paddle.ocrText(img[, cpuThreadNum][, useSlim])
- `img` {Image} 图片
- `cpuThreadNum` {Number} 识别使用的 CPU 核心数量，默认 `0`（由引擎自动决定）
- `useSlim` {Boolean} 识别输入尺寸，可选值：
  - `true` 输入尺寸 320，速度更快，**默认**
  - `false` 输入尺寸 512`(IMAGE_SIZE_FULL)`，精度更高
- `return` {Array} 字符串数组

只返回文本识别信息
```js
let res = paddle.ocrText(img);
toastLog("识别信息: " + JSON.stringify(res))
//["约定","最终相遇"]
```

## paddle.initOcr([modelPath][, cpuThreadNum])
**6.6.0 新增**
- `modelPath` {String} 自定义模型路径，绝对路径；不传则使用内置默认模型
- `cpuThreadNum` {Number} CPU 核心数量，默认 `0`（自动）
- `return` {Boolean} 是否初始化成功

手动初始化引擎（指定模型 / 线程数）。通常无需手动调用，`paddle.ocr()` 会自动初始化；当你想在识别前预热引擎、或切换配置时使用。
```js
paddle.initOcr();                    // 用默认模型初始化
paddle.initOcr("/sdcard/myModel");   // 用自定义模型初始化
```

## paddle.initOcrWithConfig(config)
**6.6.0 新增**
- `config` {Object} 配置对象，支持以下字段：
  - `modelPath` {String} 自定义模型路径（绝对路径），设置后 `useSlim` 视为 `false`
  - `useSlim` {Boolean} 输入尺寸，`true`=320`(IMAGE_SIZE_SLIM)` / `false`=512`(IMAGE_SIZE_FULL)`，默认 `true`
  - `cpuThreadNum` {Number} CPU 核心数，默认 `0`（自动）
  - `scoreThreshold` {Number} 置信度阈值，默认 `0.5`
  - `device` {String} 推理设备，可选 `"CPU"`（默认）、`"GPU"`、`"Vulkan"`
  - `imageSize` {Number} 输入尺寸，直接指定（优先级高于 `useSlim`）
  - `useFp16` {Boolean} 是否使用半精度浮点，默认 `true`
  - `isDrawTextBox` {Boolean} 是否在返回结果的 `drawBitmap` 上绘制文本框，默认 `false`
  - `detParamFilename` / `detBinFilename` {String} 检测模型文件名，默认 `det.ncnn.param` / `det.ncnn.bin`
  - `recParamFilename` / `recBinFilename` {String} 识别模型文件名，默认 `rec.ncnn.param` / `rec.ncnn.bin`
- `return` {Boolean} 是否初始化成功

用完整配置初始化引擎，适合`切换` GPU、调阈值、用自定义文件名的模型等场景。设置后后续 `paddle.ocr()` 会沿用该配置。
```js
// 切 GPU + 半精度，提速
paddle.initOcrWithConfig({ device: "GPU", useFp16: true });
// 调高置信度阈值，只保留高可信结果
paddle.initOcrWithConfig({ scoreThreshold: 0.85 });
// 自定义模型 + 自定义文件名
paddle.initOcrWithConfig({
    modelPath: "/sdcard/myModel",
    detParamFilename: "my_det.param",
    detBinFilename: "my_det.bin"
});
```

## paddle.getOcrConfig()
**6.6.0 新增**
- `return` {Object} 当前引擎配置

读取当前生效的配置（`modelPath`、`device`、`useFp16`、`scoreThreshold` 等）。
```js
log(JSON.stringify(paddle.getOcrConfig()));
```

## paddle.release()
释放 native 内存，非必要，供万一出现内存泄露时使用
```js
paddle.release();
```

## paddle.releaseDelayed([delayMillis])
**6.6.0 新增**
- `delayMillis` {Number} 延迟毫秒数，默认 `0`（立即释放）
- `return` {Boolean} 是否成功

延迟释放引擎 native 内存。适合在脚本退出前调用，避免立即释放影响后续操作。
```js
paddle.releaseDelayed();          // 立即释放
paddle.releaseDelayed(3000);      // 3 秒后释放
```

# Tessract OCR
**6.2.9 新增**
前往 github 下载完整例子：[TessractOCR](https://github.com/wilinz/autoxjs-tessocr)
# Google ML kIT OCR
**6.3.4 新增**
## gmlkit.ocr(img,Language)
- `img` {Image} 图片
- `Language` {String} 识别语言，可选值为：
   - `la` 拉丁
   - `zh` 中文
   - `sa` 梵文
   - `ja` 日语
   - `ko` 韩语
   - [更多语言](https://developers.google.cn/ml-kit/vision/text-recognition/v2/languages)
- `retrun` {Object} Json
```JS
//识别中文
let result = gmlkit.ocr(img, "zh");
log(result.text)
```
