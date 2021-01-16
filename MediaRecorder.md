# Tổng quan về MediaRecorder

Khung đa phương tiện Android bao gồm hỗ trợ chụp và mã hóa nhiều định dạng âm thanh và video phổ biến. Bạn có thể sử dụng các MediaRecorderAPI nếu được phần cứng thiết bị hỗ trợ.

# Yêu cầu quyền ghi âm thanh

Để có thể ghi âm, ứng dụng của bạn phải cho người dùng biết rằng ứng dụng sẽ truy cập đầu vào âm thanh của thiết bị. Bạn phải bao gồm thẻ quyền này trong file manifest:

```java

<uses-permission android:name="android.permission.RECORD_AUDIO" />

```

**RECORD_AUDIO** được coi là một quyền "nguy hiểm" vì nó có thể gây rủi ro cho quyền riêng tư của người dùng. Bắt đầu với Android 6.0 (API cấp 23), ứng dụng sử dụng quyền nguy hiểm phải yêu cầu người dùng phê duyệt tại thời điểm chạy. Sau khi người dùng đã cấp quyền, ứng dụng sẽ ghi nhớ và không hỏi lại. Mã mẫu dưới đây cho thấy cách thực hiện hành vi này bằng cách sử dụng ActivityCompat.requestPermissions().

# Tạo và chạy MediaRecorder

Khởi tạo một phiên bản mới của **MediaRecorder** bằng các lệnh gọi sau:

* Đặt nguồn âm thanh bằng cách sử dụng `setAudioSource()`. Bạn có thể sẽ sử dụng **MIC**

> **Lưu ý:** Hầu hết các nguồn âm thanh (bao gồm **DEFAULT**) áp dụng xử lý cho tín hiệu âm thanh. Để ghi âm thanh thô, hãy chọn **UNPROCESSED**. Một số thiết bị không hỗ trợ đầu vào chưa xử lý. Gọi `AudioManager.getProperty(AudioManager.PROPERTY_SUPPORT_AUDIO_SOURCE_UNPROCESSED)` trước để xác minh nó có sẵn. Nếu không, hãy thử sử dụng **VOICE_RECOGNITION** thay thế, không sử dụng AGC hoặc ngăn tiếng ồn. Bạn có thể sử dụng **UNPROCESSED** làm nguồn âm thanh ngay cả khi thuộc tính không được hỗ trợ, nhưng không có gì đảm bảo liệu tín hiệu sẽ không được xử lý hay không trong trường hợp đó.

* Đặt định dạng tệp đầu ra bằng cách sử dụng `setOutputFormat()`. Lưu ý rằng bắt đầu với Android 8.0 (API cấp 26) **MediaRecorder** hỗ trợ định dạng MPEG2_TS, rất hữu ích để phát trực tuyến:

 ```java

mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.MPEG_2_TS);

```

* Đặt tên tệp đầu ra bằng cách sử dụng `setOutputFile()`. Bạn phải chỉ định một bộ mô tả tệp đại diện cho một tệp thực tế.

* Đặt bộ mã hóa âm thanh bằng cách sử dụng `setAudioEncoder()`.

* Hoàn tất quá trình khởi tạo bằng cách gọi `prepare()`.

Khởi động và dừng đầu ghi bằng cách gọi `start()` và `stop()` lần lượt.

Khi bạn hoàn tất **MediaRecorder** phiên bản, hãy giải phóng tài nguyên của nó càng sớm càng tốt bằng cách gọi `release()`.

> **Lưu ý:** Trên các thiết bị chạy Android 9 (API cấp 28) trở lên, các ứng dụng chạy trong nền không thể truy cập micrô. Do đó, ứng dụng của bạn chỉ nên ghi lại âm thanh khi nó ở nền trước hoặc khi bạn bao gồm một phiên bản của dịch vụ **MediaRecorder** ở nền trước .


# Sử dụng MediaMuxer để ghi nhiều kênh
# Thêm siêu dữ liệu
> Tham khảo thêm trên trang [Android Developer](https://developer.android.com/guide/topics/media/mediarecorder#mediamuxer)

# Sample code

```java

public class AudioRecordTest extends AppCompatActivity {

    private static final String LOG_TAG = "AudioRecordTest";
    private static final int REQUEST_RECORD_AUDIO_PERMISSION = 200;
    private static String fileName = null;

    private RecordButton recordButton = null;
    private MediaRecorder recorder = null;

    private PlayButton   playButton = null;
    private MediaPlayer   player = null;

    // Requesting permission to RECORD_AUDIO
    private boolean permissionToRecordAccepted = false;
    private String [] permissions = {Manifest.permission.RECORD_AUDIO};

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        switch (requestCode){
            case REQUEST_RECORD_AUDIO_PERMISSION:
                permissionToRecordAccepted  = grantResults[0] == PackageManager.PERMISSION_GRANTED;
                break;
        }
        if (!permissionToRecordAccepted ) finish();

    }

    private void onRecord(boolean start) {
        if (start) {
            startRecording();
        } else {
            stopRecording();
        }
    }

    private void onPlay(boolean start) {
        if (start) {
            startPlaying();
        } else {
            stopPlaying();
        }
    }

    private void startPlaying() {
        player = new MediaPlayer();
        try {
            player.setDataSource(fileName);
            player.prepare();
            player.start();
        } catch (IOException e) {
            Log.e(LOG_TAG, "prepare() failed");
        }
    }

    private void stopPlaying() {
        player.release();
        player = null;
    }

    private void startRecording() {
        recorder = new MediaRecorder();
        recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
        recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
        recorder.setOutputFile(fileName);
        recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);

        try {
            recorder.prepare();
        } catch (IOException e) {
            Log.e(LOG_TAG, "prepare() failed");
        }

        recorder.start();
    }

    private void stopRecording() {
        recorder.stop();
        recorder.release();
        recorder = null;
    }

    class RecordButton extends Button {
        boolean mStartRecording = true;

        OnClickListener clicker = new OnClickListener() {
            public void onClick(View v) {
                onRecord(mStartRecording);
                if (mStartRecording) {
                    setText("Stop recording");
                } else {
                    setText("Start recording");
                }
                mStartRecording = !mStartRecording;
            }
        };

        public RecordButton(Context ctx) {
            super(ctx);
            setText("Start recording");
            setOnClickListener(clicker);
        }
    }

    class PlayButton extends Button {
        boolean mStartPlaying = true;

        OnClickListener clicker = new OnClickListener() {
            public void onClick(View v) {
                onPlay(mStartPlaying);
                if (mStartPlaying) {
                    setText("Stop playing");
                } else {
                    setText("Start playing");
                }
                mStartPlaying = !mStartPlaying;
            }
        };

        public PlayButton(Context ctx) {
            super(ctx);
            setText("Start playing");
            setOnClickListener(clicker);
        }
    }

    @Override
    public void onCreate(Bundle icicle) {
        super.onCreate(icicle);

        // Record to the external cache directory for visibility
        fileName = getExternalCacheDir().getAbsolutePath();
        fileName += "/audiorecordtest.3gp";

        ActivityCompat.requestPermissions(this, permissions, REQUEST_RECORD_AUDIO_PERMISSION);

        LinearLayout ll = new LinearLayout(this);
        recordButton = new RecordButton(this);
        ll.addView(recordButton,
                new LinearLayout.LayoutParams(
                        ViewGroup.LayoutParams.WRAP_CONTENT,
                        ViewGroup.LayoutParams.WRAP_CONTENT,
                        0));
        playButton = new PlayButton(this);
        ll.addView(playButton,
                new LinearLayout.LayoutParams(
                        ViewGroup.LayoutParams.WRAP_CONTENT,
                        ViewGroup.LayoutParams.WRAP_CONTENT,
                        0));
        setContentView(ll);
    }

    @Override
    public void onStop() {
        super.onStop();
        if (recorder != null) {
            recorder.release();
            recorder = null;
        }

        if (player != null) {
            player.release();
            player = null;
        }
    }
}

```




