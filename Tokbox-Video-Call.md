# Dillinger

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

Tokbox là nền tẳng video call được đánh giá rất cao, thuộc top 10 nền tảng video call xịn nhất hiện tại

# Tokbox Features
  - Video call 1-1, group
  - Voice call only
  - Custom Publish resource
  - Thống kê trạng thái cuộc gọi
# Ưu điểm
  - Hình ảnh sắc nét
  - Độ trễ thấp
  - Ít giật lag
  - Resolution lên đến 1280*720
  - Support cả H264 và VP8
# Nhược điểm
  - Thời gian connect session lâu ~3s

# Implement
--------

Thêm đoạn này vào build.gradle của project

```gradlemaven { url "http://tokbox.bintray.com/maven" }```

Thêm đoạn này vào build.gradle của app
```gradle
dependencies {
  implementation 'com.opentok.android:opentok-android-sdk:2.18.1'
}
```
>Lên trang chủ của Tokbox để biết version mới nhất [Tokbox][1]


ProGuard
--------
Nhớ thêm đoạn này vào không build release nó crash 

```pro
-keep class com.opentok.** { *; }
-dontwarn com.opentok.**
```

Triển khai Tokbox như thế nào?
-------------------
Cách đơn giản nhất để triển khai là clone [Sample][2] của thằng Tokbox về

Mở Project Basic-Video-Chat

Trong class OpenTokConfig.java

```java
    // Replace with your OpenTok API key
    public static final String API_KEY = "";
    // Replace with a generated Session ID
    public static final String SESSION_ID = "";
    // Replace with a generated token (from the dashboard or using an OpenTok server SDK)
    public static final String TOKEN = "";
```
>Chúng ta sẽ thấy nó có 3 tham số cần phải config. 3 tham số đó cần lấy trên [Dashboard][3] của thằng Tokbox
Phải đăng kí tài khoản thì mới có. Việc đăng kí tài khoản khá dễ dàng, sau khi đăng kí nó sẽ cho mình 1 ít tiền để test. Nếu test 1-1 thì dùng vài tháng cũng không hết.


* **API_KEY**
>Mỗi app có 1 API_KEY nó không bao giờ thay đổi
* **SESSION_ID**
>Mỗi sessionId đại diện cho 1 cuộc gọi
>
>Có 2 loại:
>
>Router: Thông qua Media server, có thể record được
>
>Relayed: P2P, không support record

* **TOKEN**
>Mỗi token đại diện cho 1 user tham gia video call. 1 session có thể có nhiều token

Status
------
Version 4 is now released and stable. Updates are released periodically with new features and bug fixes.

Comments/bugs/questions/pull requests are always welcome! Please read [CONTRIBUTING.md][5] on how to report issues.

Compatibility
-------------

 * **Minimum Android SDK**: Glide v4 requires a minimum API level of 14.
 * **Compile Android SDK**: Glide v4 requires you to compile against API 26 or later.

 If you need to support older versions of Android, consider staying on [Glide v3][14], which works on API 10, but is not actively maintained.

 * **OkHttp 3.x**: There is an optional dependency available called `okhttp3-integration`, see the [docs page][23].
 * **Volley**: There is an optional dependency available called `volley-integration`, see the [docs page][24].
 * **Round Pictures**: `CircleImageView`/`CircularImageView`/`RoundedImageView` are known to have [issues][18] with `TransitionDrawable` (`.crossFade()` with `.thumbnail()` or `.placeholder()`) and animated GIFs, use a [`BitmapTransformation`][19] (`.circleCrop()` will be available in v4) or `.dontAnimate()` to fix the issue.
 * **Huge Images** (maps, comic strips): Glide can load huge images by downsampling them, but does not support zooming and panning `ImageView`s as they require special resource optimizations (such as tiling) to work without `OutOfMemoryError`s.

Build
-----
Building Glide with gradle is fairly straight forward:

```shell
git clone https://github.com/bumptech/glide.git
cd glide
./gradlew jar
```

**Note**: Make sure your *Android SDK* has the *Android Support Repository* installed, and that your `$ANDROID_HOME` environment
variable is pointing at the SDK or add a `local.properties` file in the root project with a `sdk.dir=...` line.

Samples
-------
Follow the steps in the [Build](#build) section to set up the project and then:

```shell
./gradlew :samples:flickr:run
./gradlew :samples:giphy:run
./gradlew :samples:svg:run
./gradlew :samples:contacturi:run
```
You may also find precompiled APKs on the [releases page][1].

Development
-----------
Follow the steps in the [Build](#build) section to setup the project and then edit the files however you wish.
[Android Studio][26] cleanly imports both Glide's source and tests and is the recommended way to work with Glide.

To open the project in Android Studio:

1. Go to *File* menu or the *Welcome Screen*
2. Click on *Open...*
3. Navigate to Glide's root directory.
4. Select `setting.gradle`

For more details, see the [Contributing docs page][27].

Getting Help
------------
To report a specific problem or feature request, [open a new issue on Github][5]. For questions, suggestions, or
anything else, email [Glide's discussion group][6], or join our IRC channel: [irc.freenode.net#glide-library][13].

Contributing
------------
Before submitting pull requests, contributors must sign Google's [individual contributor license agreement][7].

Thanks
------
* The **Android team** and **Jake Wharton** for the [disk cache implementation][8] Glide's disk cache is based on.
* **Dave Smith** for the [GIF decoder gist][9] Glide's GIF decoder is based on.
* **Chris Banes** for his [gradle-mvn-push][10] script.
* **Corey Hall** for Glide's [amazing logo][11].
* Everyone who has contributed code and reported issues!

Author
------
Sam Judd - @sjudd on GitHub, @samajudd on Twitter

License
-------
BSD, part MIT and Apache 2.0. See the [LICENSE][16] file for details.

Disclaimer
---------
This is not an official Google product.

[1]: https://tokbox.com/developer/sdks/android/
[2]: https://github.com/opentok/opentok-android-sdk-samples
[3]: https://tokbox.com/account/#/
[4]: https://www.jetbrains.com/idea/download/
[5]: https://github.com/bumptech/glide/blob/master/CONTRIBUTING.md
[6]: https://groups.google.com/forum/#!forum/glidelibrary
[7]: https://developers.google.com/open-source/cla/individual
[8]: https://github.com/JakeWharton/DiskLruCache
[9]: https://gist.github.com/devunwired/4479231
[10]: https://github.com/chrisbanes/gradle-mvn-push
[11]: static/glide_logo.png
[12]: https://github.com/bumptech/glide/wiki/Integration-Libraries
[13]: http://webchat.freenode.net/?channels=glide-library
[14]: https://github.com/bumptech/glide/tree/3.0
[15]: https://github.com/bumptech/glide/tree/master
[16]: https://github.com/bumptech/glide/blob/master/LICENSE
[17]: http://bumptech.github.io/glide/dev/snapshots.html
[18]: https://github.com/bumptech/glide/issues?q=is%3Aissue+CircleImageView+OR+CircularImageView+OR+RoundedImageView
[19]: https://github.com/wasabeef/glide-transformations
[20]: https://bumptech.github.io/glide/
[22]: https://muyangmin.github.io/glide-docs-cn/
[23]: http://bumptech.github.io/glide/int/okhttp3.html
[24]: http://bumptech.github.io/glide/int/volley.html
[25]: http://bumptech.github.io/glide/doc/download-setup.html#proguard
[26]: https://developer.android.com/studio/index.html
[27]: http://bumptech.github.io/glide/dev/contributing.html
[28]: http://bumptech.github.io/glide/doc/download-setup.html
