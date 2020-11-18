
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

Connect Session
------
```java
 mSession = new Session.Builder(this, apiKey, sessionId).build();
 mSession.setSessionListener(this);
 mSession.connect(token);
 
 	@Override
    public void onConnected(Session session) {

        Log.d(LOG_TAG, "onConnected: Connected to session: "+session.getSessionId());

        // initialize Publisher and set this object to listen to Publisher events
        mPublisher = new Publisher.Builder(this).build();
        mPublisher.setPublisherListener(this);

        // set publisher video style to fill view
        mPublisher.getRenderer().setStyle(BaseVideoRenderer.STYLE_VIDEO_SCALE,
                BaseVideoRenderer.STYLE_VIDEO_FILL);
        mPublisherViewContainer.addView(mPublisher.getView());
        if (mPublisher.getView() instanceof GLSurfaceView) {
            ((GLSurfaceView) mPublisher.getView()).setZOrderOnTop(true);
        }

        mSession.publish(mPublisher);
    }

    @Override
    public void onDisconnected(Session session) {

        Log.d(LOG_TAG, "onDisconnected: Disconnected from session: "+session.getSessionId());
    }

    @Override
    public void onStreamReceived(Session session, Stream stream) {

        Log.d(LOG_TAG, "onStreamReceived: New Stream Received "+stream.getStreamId() + " in session: "+session.getSessionId());

        if (mSubscriber == null) {
            mSubscriber = new Subscriber.Builder(this, stream).build();
            mSubscriber.getRenderer().setStyle(BaseVideoRenderer.STYLE_VIDEO_SCALE, BaseVideoRenderer.STYLE_VIDEO_FILL);
            mSubscriber.setSubscriberListener(this);
            mSession.subscribe(mSubscriber);
            mSubscriberViewContainer.addView(mSubscriber.getView());
        }
    }

    @Override
    public void onStreamDropped(Session session, Stream stream) {

        Log.d(LOG_TAG, "onStreamDropped: Stream Dropped: "+stream.getStreamId() +" in session: "+session.getSessionId());

        if (mSubscriber != null) {
            mSubscriber = null;
            mSubscriberViewContainer.removeAllViews();
        }
    }

    @Override
    public void onError(Session session, OpentokError opentokError) {
        Log.e(LOG_TAG, "onError: "+ opentokError.getErrorDomain() + " : " +
                opentokError.getErrorCode() + " - "+opentokError.getMessage() + " in session: "+ session.getSessionId());

        showOpenTokError(opentokError);
    }
```
>Khi thực hiện connect session tokbox đẩy về callback với các method trên
```java
@Override
public void onConnected(Session session) {

}
```
>Method này được gọi khi connect session thành công. Ở đây cần tạo Publisher và đẩy data đi. Khi tạo Publisher chúng ta có thể lấy video local thông qua method 
```java 
mPublisher.getView()
```
>Sau khi lấy được local view thì add vào view của mình thôi, như vậy là có video local rồi
```java
@Override
public void onStreamReceived(Session session, Stream stream) {

}
```
>Method này được gọi khi nhận được stream từ các Publisher khác. Mình chỉ cần lấy ra stream và hiển thị lên thôi. Cùng giống như Publisher, thằng Subscriber này cũng lấy được view ra thông qua method
```java 
mSubscriber.getView()
```
>Như vậy mình đã có remote view, add vào view của mình là xong. Đến bước này là có cả remote và local view
>
>Audio thì không cần lo vì nó tự record và play rồi.

[1]: https://tokbox.com/developer/sdks/android/
[2]: https://github.com/opentok/opentok-android-sdk-samples
[3]: https://tokbox.com/account/#/
