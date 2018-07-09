# RNFetchBlob.fs

File System API was introduced in `0.5.0`, including the following methods
- [Differences between File Source (read it first)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#differences-between-file-source)
- [asset (0.6.2)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#assetfilenamestringstring)
- [dirs](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#dirs)
- [createFile](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#createfilepath-data-encodingpromise)
- [writeFile (0.6.0)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#writefilepathstring-contentstring--array-encodingstringpromise)
- [appendFile (0.6.0) ](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#appendfilepathstring-contentstring--arraynumber-encodingstring-promisenumber)
- [readFile (0.6.0)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#readfilepath-encodingpromise)
- [hash (0.10.9)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#hashpath-algorithm-promise)
- [readStream](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#readstreampath-encoding-buffersize-interval-promisernfbreadstream)
- [writeStream](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#writestreampathstring-encodingstringpromise)
- [unlink](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#unlinkpathstringpromise)
- [mkdir](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#mkdirpathstringpromise)
- [ls](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#lspathstringpromise)
- [mv](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#mvfromstring-tostringpromise)
- [cp](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#cpsrcstring-deststringpromise)
- [exists](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#existspathstringpromise)
- [isDir](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#isdirpathstringpromise)
- [stat](#user-content-statpathstringpromisernfetchblobstat)
- [lstat](#user-content-lstatpathstringpromisernfetchblobstat)
- [scanFile (Android only)](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#scanfilepathstringpromise-androi-only)
- [df (check free storage space)](#user-content-df)

## Differences between File Source

`fs` APIs provides file access ability to your app, there're generally 3 kinds of file you may need to know when using `fs` APIs.

**Normal Files**

These files are created by your app using `fs`, or `fetch` API, you can do any operation on these files.

**Asset Files**

Assets files are compiled into the app bundle so generally they're on `readonly` mode, only the following operations work on asset files.

- cp
- readFile
- readStream
- stat

You can also pass a path of asset file to body of a `fetch` request by wrap it using `fs.asset`. 

```js
const { fs, fetch, wrap } = RNFetchBlob

fetch('POST', 'http://myupload.com/upload', { 
    'Content-Type' : 'application/octet-stream' },
    wrap(fs.asset('my-asset-file.png')))
```

*For Android*: Gradle will compress bundled assets by default. In order to interact with asset files with this module, compression **must** be disabled. Please see [How to access files from assets](https://github.com/wkh237/react-native-fetch-blob/wiki/Trouble-Shooting#how-to-access-files-from-assets) for more detail.

**Files from Camera Roll**

Files come from `CameraRoll` has a different kind of URI, which should looks like `assets-library://` on IOS and `content://` on Android, these files are just like asset files. 

- These files are `readonly`, you **CAN NOT** change them. 
- You **CAN** `copy` and `read` these files. 
- You **CAN** pass these kind of URI to body of `fetch` request directly (use `wrap`).

---

## dirs

This constant is a hash map containing commonly used folders:
- DocumentDir
- CacheDir
- MainBundleDir (Can be used to access files embedded on iOS apps only)
- DCIMDir (Android Only)
- DownloadDir (Android Only)
- MusicDir (Android Only)
- PictureDir (Android Only)
- MovieDir (Android Only)
- RingtoneDir (Android Only)
- SDCardDir (0.9.5+ Android Only)

```js
const dirs = RNFetchBlob.fs.dirs
console.log(dirs.DocumentDir)
console.log(dirs.CacheDir)
console.log(dirs.DCIMDir)
console.log(dirs.DownloadDir)
```
> If you're going to make downloaded file visible in Android `Downloads` app, please see [Show Downloaded File and Notification in Android Downloads App](#user-content-show-downloaded-file-and-notifiction-in-android-downloads-app).

## createFile(path, data, encoding):Promise

### path:`string`
The path which this new file will be created.
### data:`string` | `Array<number>`
Content of the new file, when `encoding` is `ascii`, this argument shoud be an array contains number 0~255.
### encoding:`utf8` | `base64` | `ascii` | `uri`
Encoding of content.

the following expressions are equivalent.

```js
const fs = RNFetchBlob.fs
const base64 = RNFetchBlob.base64
fs.createFile(NEW_FILE_PATH, 'foo', 'utf8')
fs.createFile(NEW_FILE_PATH, [102, 111, 111], 'ascii')
fs.createFile(NEW_FILE_PATH, base64.encode('foo'), 'base64')
fs.createFile(PATH_TO_WRITE, PATH_TO_ANOTHER_FILE, 'uri')
```

## writeFile(path:string, content:string | Array<number>, encoding:string):Promise<WriteStream>

`0.6.0`

### path:`string`
The path of the file to write.
### content:`string` | `Array<number>`
Data that write to the `path`, should be an utf8/base64 encoded string, or an array containing numbers between 0-255.
### encoding:`utf8` | `base64` | `ascii` | `uri`
Encoding of input data.

`writeFile` API replaces content in the file, if you're going to append data to existing file, you should use `appendFile` or `writeStream`.

```js

// write UTF8 data to file
RNFetchBlob.fs.writeFile(PATH_TO_WRITE, 'foo', 'utf8')
              .then(()=>{ ... })
// write bytes to file
RNFetchBlob.fs.writeFile(PATH_TO_WRITE, [102,111,111], 'ascii')
              .then(()=>{ ... })
// write base64 data to file
RNFetchBlob.fs.writeFile(PATH_TO_WRITE, RNFetchBlob.base64.encode('foo'), 'base64')
              .then(()=>{ ... })
// write file using content of another file
RNFetchBlob.fs.writeFile(PATH_TO_WRITE, PATH_TO_ANOTHER_FILE, 'uri')
              .then(()=>{ ... })

// the file should have content
// foo

```

## writeStream(path:string, encoding:string):Promise<WriteStream>

`0.5.0`

### path:`string`
The path to the file the stream is writing to.
### encoding:`utf8` | `base64` | `ascii`
Encoding of input data.
### append:`boolean`(optional, default to `false`)
Will new data append after existing file or not.

Calling `writeStream` method will returns a Promise, which resolves a `RNFetchBlobWriteSteam` instance when stream opened successfully.

```js
// write utf8 data
RNFetchBlob.fs.writeStream(PATH_TO_WRITE, 'utf8')
    .then((stream) => {
        stream.write('foo')
        return stream.close()
    })
// write ASCII data
RNFetchBlob.fs.writeStream(PATH_TO_WRITE, 'ascii')
    .then((stream) => {
        // write char `f`
        stream.write([102])
        // write char `o`, `o`
        stream.write([111,111])
        return stream.close()
    })
// write BASE64
RNFetchBlob.fs.writeStream(PATH_TO_WRITE, 'base64')
    .then((stream) => {
        stream.write(RNFetchBlob.base64.encode('foo'))
        return stream.close()
    })

```


## appendFile(path:string, content:string | Array&lt;number&gt;, encoding:string): Promise&lt;number&gt;

`0.6.0`

### path:`string`
The path of the file to write.
### content:`string` | `Array<number>`
Data that write to the `path`, should be an utf8/base64 encoded string, or an array contains numbers between 0-255.
### encoding:`utf8` | `base64` | `ascii` | `uri`
Encoding of input data.

`appendFile` is going to append `content` after existing data. If you want to overwrite the existing file content you should use `writeFile` or `writeStream`.

If the file `path` does not exist it will be created (if possible).

`appendFile` returns a promise that resolves with the number of bytes that were written. Note that for UTF-8 strings the size does not necessarily equal the number of characters.

```js

// write UTF8 data to file
RNFetchBlob.fs.appendFile(PATH_TO_WRITE, 'foo', 'utf8')
              .then(()=>{ ... })
// write bytes to file
RNFetchBlob.fs.appendFile(PATH_TO_WRITE, [102,111,111], 'ascii')
              .then(()=>{ ... })
// write base64 data to file
RNFetchBlob.fs.appendFile(PATH_TO_WRITE, RNFetchBlob.base64.encode('foo'), 'base64')
              .then(()=>{ ... })

// the file should have content
// foofoofoo

// write file using content of another file
RNFetchBlob.fs.appendFile(PATH_TO_WRITE, PATH_TO_READ_FROM, 'uri')
              .then(()=>{ ... })

```

## readFile(path, encoding):Promise<data>

`0.6.0`

### path:`string`
Path of the file to file.
### encoding:`string`
Decoder to decode the file data, should be one of `base64`, `ascii`, and `utf8`, it uses `utf8` by default.

Read the file from the given path, if the file is large, you should consider use `readStream` instead.

```js
RNFetchBlob.fs.readFile(PATH_TO_READ, 'base64')
.then((data) => {
  // handle the data ..
})
```
NOTICE: On iOS platform the directory path will be changed every time you access to the file system. So if you need read file on iOS, you need to get dir path first and concat file name with it.

```js
// fileUri is a string like "file:///var/mobile/Containers/Data/Application/9B754FAA-2588-4FEC-B0F7-6D890B7B4681/Documents/filename"
if (Platform.OS === 'ios') {
  let arr = fileUri.split('/')
  const dirs = RNFetchBlob.fs.dirs
  filePath = `${dirs.DocumentDir}/${arr[arr.length - 1]}`
} else {
  filePath = audioDataUri
}
```

## hash(path, algorithm): Promise<string>

`0.10.9`

### path: `string`
Path to the file.
### algorithm: 'md5' | 'sha1' | 'sha224' | 'sha256' | 'sha384' | 'sha512'
The hash algorithm to use.

Read the file from the given path and calculate a cryptographic hash sum over its contents.

```js
RNFetchBlob.fs.hash(PATH_TO_READ, 'sha256')
.then((hash) => {
  // ..
})
```


## readStream(path, encoding, bufferSize, interval): Promise<[RNFBReadStream](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#user-content-rnfetchblobreadstream)>

`0.5.0`

### path: `string`
The path to the file the stream is reading from.
### encoding: `string`
Encoding of the data.
### bufferSize: `number` (optional)
Buffer size of read stream, default to `4096` and `4095`(when encoding is `base64`)
### interval: `number` (optional, default is 10, -1 to disable)
`0.9.4`
This argument is introduced in 0.9.4, which limits the event dispatch frequency when sending chunks to JS context. You should set appropriate value along with bufferSize when reading large file. The number specifies the amount of time _in milliseconds_.

`readStream` returns a promise which will resolve [RNFetchBlobReadStream](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#user-content-rnfetchblobreadstream).

```js
RNFetchBlob.fs.readStream(PATH_TO_READ, 'utf8')
    .then((stream) => {
        let data = ''
        stream.open()
        stream.onData((chunk) => {
            data += chunk
        })
        stream.onEnd(() => {
            console.log(data)
        })
    })
```

## mkdir(path:string):Promise

`0.5.0`

Create a directory named `path`

```js
RNFetchBlob.fs.mkdir(PATH_TO_CREATE)
.then(() => { ... })
.catch((err) => { ... })
```

The function rejects with an error if the given path already exists.

## ls(path:string):Promise<Array<String>>

`0.5.0`

List files and directories in a `path`

```js
RNFetchBlob.fs.ls(PATH_TO_LIST)
    // files will an array contains filenames
    .then((files) => {
        console.log(files)
    })
```

## mv(from:string, to:string):Promise

`0.5.0`

Move a file's location

```js
RNFetchBlob.fs.mv(FROM_PATH, TO_PATH)
.then(() => { ... })
.catch(() => { ... })
```

## cp(src:string, dest:string):Promise

Copy a file.

```js
RNFetchBlob.fs.cp(SRC_PATH, DEST_PATH)
.then(() => { ... })
.catch(() => { ... })
```

## exists(path:string):Promise<boolean>

`0.5.0`

Check if a file exist at `path`

```js
RNFetchBlob.fs.exists(PATH_OF_FILE)
.then((exist) => {
    console.log(`file ${exist ? '' : 'not'} exists`)
})
.catch(() => { ... })
```

## isDir(path:string):Promise<boolean>

Check the file at `path` is a directory or not. Resolves with `false` when the path is not a directory, or it does not exists.

```js
RNFetchBlob.fs.isDir(PATH_OF_FILE)
.then((isDir) => {
    console.log(`file is ${isDir ? '' : 'not'} a directory`)
})
```

## unlink(path:string):Promise<boolean>

`0.5.0`

Delete a file at `path`.

Note that there will be no error if the file to be deleted does not exist.

```js
RNFetchBlob.fs.unlink(path)
.then(() => { ... })
.catch((err) => { ... })
```

## lstat(path:string):Promise<[RNFetchBlobStat](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#rnfetchblobstat)>

`0.5.0`

Get statistic data of files in a directory, the result data will be an array of [RNFetchBlobStat](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#rnfetchblobstat) object.

```js
RNFetchBlob.fs.lstat(PATH_OF_A_FOLDER)
    .then((stats) => {})
    .catch((err) => {})
```

## stat(path:string):Promise<[RNFetchBlobStat](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#rnfetchblobstat)>

`0.5.0`

Similar get statistic a data or a directory. the result data will be a [RNFetchBlobStat](https://github.com/wkh237/react-native-fetch-blob/wiki/Classes#rnfetchblobstat) object.

```js
RNFetchBlob.fs.stat(PATH_OF_THE_TARGET)
    .then((stats) => {})
    .catch((err) => {})
```

## scanFile(path:string):Promise (Android Only)

`0.5.1`

Connect `Media Scanner` and scan the file. see [Android Media Scanner, and Downloads App Support](https://github.com/wkh237/react-native-fetch-blob#user-content-android-media-scanner-and-download-manager-support) chapter for more information.

## asset(filename:string):string

`0.6.2`

When the file comes from app bundle assets, you should use this method to prepend a prefix `bundle-assets://` so that the fs APIs know this is a file in app bundle. 

```js
let path = RNFetchBlob.fs.asset('my-asset.jpg')
```

Asset files are `readonly`, therefore there's some limitations when dealing with assets. Please see [Differences between File Source](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#differences-between-file-source) for more detail.


## df():Promise<{ free: number, total: number }>

`0.10.0`

Get free and total disk space of the device.

returns an object with properties `free` and `total` on iOS.

Example:

```js
RNFetchBlob.fs.df()
    .then((response) => {
        console.log('Free space in bytes: ' + response.free);
        console.log('Total space in bytes: ' + response.total);
})

```

For Android:

returns an object with properties `internal_free`, `internal_total`, `external_free` and `external_total` on android.
