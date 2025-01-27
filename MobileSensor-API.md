Dưới đây là danh sách các loại cảm biến (sensor) mà cả **iOS** và **Android** đều cung cấp cho các lập trình viên:

---

# **1. Gia tốc kế (Accelerometer)**
<p><strong>Gia tốc kế</strong> là cảm biến đo gia tốc tuyến tính của thiết bị theo 3 trục <strong>X</strong>, <strong>Y</strong>, và <strong>Z</strong>. Dữ liệu từ gia tốc kế thường được sử dụng để:</p>
<ul>
<li>Phát hiện hướng nghiêng của thiết bị.</li>
<li>Nhận diện chuyển động (ví dụ: bước chân, lắc thiết bị).</li>
<li>Xác định rung động hoặc độ ổn định của thiết bị.</li>
</ul>
<hr>
<h3><strong>Cách hoạt động</strong></h3>
<ol>
<li><strong>Trục X</strong>: Gia tốc theo chiều ngang từ trái sang phải.</li>
<li><strong>Trục Y</strong>: Gia tốc theo chiều dọc từ dưới lên trên.</li>
<li><strong>Trục Z</strong>: Gia tốc theo chiều vuông góc với màn hình (ra hoặc vào).</li>
</ol>
<hr>
<h3><strong>Sample Code</strong></h3>
<h4><strong>Trên iOS (Swift)</strong></h4>
<pre><code class="language-swift">import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Kiểm tra gia tốc kế có khả dụng không
        if motionManager.isAccelerometerAvailable {
            motionManager.accelerometerUpdateInterval = 0.1 // Cập nhật mỗi 0.1 giây
            
            // Bắt đầu cập nhật gia tốc kế
            motionManager.startAccelerometerUpdates(to: OperationQueue.main) { data, error in
                guard let accelerometerData = data, error == nil else {
                    print("Error: \(error?.localizedDescription ?? "Unknown error")")
                    return
                }
                
                // Lấy dữ liệu từ gia tốc kế
                let x = accelerometerData.acceleration.x
                let y = accelerometerData.acceleration.y
                let z = accelerometerData.acceleration.z
                
                print("Accelerometer Data - x: \(x), y: \(y), z: \(z)")
            }
        } else {
            print("Accelerometer is not available")
        }
    }
}
</code></pre>
<h4><strong>Giải thích:</strong></h4>
<ol>
<li><strong><code inline="">CMMotionManager</code></strong>: Dùng để truy cập cảm biến chuyển động.</li>
<li><strong><code inline="">startAccelerometerUpdates</code></strong>: Bắt đầu lắng nghe dữ liệu gia tốc.</li>
<li><strong><code inline="">accelerometerUpdateInterval</code></strong>: Đặt thời gian cập nhật.</li>
</ol>
<hr>
<h4><strong>Trên Android (Kotlin)</strong></h4>
<pre><code class="language-kotlin">import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var accelerometer: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Lấy SensorManager
        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager

        // Lấy cảm biến gia tốc
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

        // Đăng ký lắng nghe cảm biến
        accelerometer?.let {
            sensorManager.registerListener(this, it, SensorManager.SENSOR_DELAY_UI)
        }
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_ACCELEROMETER) {
            val x = event.values[0]
            val y = event.values[1]
            val z = event.values[2]

            println("Accelerometer Data - x: $x, y: $y, z: $z")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {
        // Không cần xử lý trong trường hợp này
    }

    override fun onDestroy() {
        super.onDestroy()
        // Hủy đăng ký cảm biến để tiết kiệm tài nguyên
        sensorManager.unregisterListener(this)
    }
}
</code></pre>
<h4><strong>Giải thích:</strong></h4>
<ol>
<li><strong><code inline="">SensorManager</code></strong>: Dùng để quản lý các cảm biến.</li>
<li><strong><code inline="">Sensor.TYPE_ACCELEROMETER</code></strong>: Xác định loại cảm biến là gia tốc kế.</li>
<li><strong><code inline="">onSensorChanged</code></strong>: Callback nhận dữ liệu từ cảm biến.</li>
<li><strong><code inline="">registerListener</code></strong>: Đăng ký lắng nghe dữ liệu cảm biến.</li>
</ol>
<hr>
<h3><strong>So sánh giữa iOS và Android</strong></h3>

Yếu tố | iOS | Android
-- | -- | --
API | CoreMotion | SensorManager
Dữ liệu trả về | { x, y, z } | { x, y, z }
Tần suất cập nhật | Tùy chỉnh qua accelerometerUpdateInterval | Tùy chỉnh qua SensorManager delay.
Xử lý hủy tài nguyên | Không cần hủy thủ công | Cần unregisterListener khi không dùng.


<p>Cả hai nền tảng đều cung cấp cách sử dụng đơn giản và tương tự, chỉ khác biệt trong cách thức truy cập vào cảm biến.</p></body></html>

---

# **2. Con quay hồi chuyển (Gyroscope)**
<p><strong>Gyroscope</strong> (cảm biến con quay hồi chuyển) đo <strong>tốc độ góc</strong> quanh các trục (x, y, z). Nó cho phép thiết bị phát hiện và phản hồi nhanh các chuyển động hoặc xoay trục, nhờ đó cải thiện dữ liệu từ gia tốc kế.</p>
<p><strong>Ứng dụng thực tế:</strong></p>
<ul>
<li>Trò chơi AR/VR: Theo dõi chuyển động đầu.</li>
<li>Điều hướng 3D: Cung cấp dữ liệu chính xác hơn khi thiết bị xoay.</li>
<li>Ổn định hình ảnh trong camera.</li>
</ul>
<hr>
<h3>Sample Code: iOS (Swift)</h3>
<p>Trên iOS, bạn sử dụng thư viện <strong>CoreMotion</strong> để truy cập dữ liệu từ Gyroscope.</p>
<pre><code class="language-swift">import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        if motionManager.isGyroAvailable {
            motionManager.gyroUpdateInterval = 0.1 // Cập nhật mỗi 0.1 giây
            motionManager.startGyroUpdates(to: OperationQueue.main) { (data, error) in
                if let error = error {
                    print("Error: \(error.localizedDescription)")
                    return
                }
                
                if let data = data {
                    let x = data.rotationRate.x
                    let y = data.rotationRate.y
                    let z = data.rotationRate.z
                    print("Gyro Data: x=\(x), y=\(y), z=\(z)")
                }
            }
        } else {
            print("Gyroscope is not available.")
        }
    }
}
</code></pre>
<hr>
<h3>Sample Code: Android (Kotlin)</h3>
<p>Trên Android, bạn sử dụng <strong>SensorManager</strong> và <strong>SensorEventListener</strong> để truy cập dữ liệu Gyroscope.</p>
<pre><code class="language-kotlin">import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var gyroscope: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        // Lấy SensorManager và Gyroscope Sensor
        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        gyroscope = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE)

        if (gyroscope == null) {
            println("Gyroscope sensor is not available.")
        }
    }

    override fun onResume() {
        super.onResume()
        gyroscope?.also { sensor -&gt;
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_UI)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        event?.let {
            val x = it.values[0] // Tốc độ xoay trục X
            val y = it.values[1] // Tốc độ xoay trục Y
            val z = it.values[2] // Tốc độ xoay trục Z
            println("Gyro Data: x=$x, y=$y, z=$z")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {
        // Không cần xử lý trong trường hợp này
    }
}
</code></pre>
<hr>
<h3>So sánh hai nền tảng</h3>

Thuộc tính | iOS (CoreMotion) | Android (SensorManager)
-- | -- | --
Thư viện sử dụng | CoreMotion | SensorManager
Cập nhật dữ liệu | CMGyroData.rotationRate | SensorEvent.values
Tần suất cập nhật | gyroUpdateInterval | SENSOR_DELAY_UI, SENSOR_DELAY_FASTEST
Hỗ trợ thêm | Tích hợp tốt với ARKit | Cấp quyền và tương thích đa thiết bị


<p>Cả hai đều dễ dàng tích hợp và cung cấp dữ liệu chính xác khi sử dụng Gyroscope.</p></body></html>

---

# **3. Từ kế (Magnetometer)**
- **Chức năng**: Đo cường độ từ trường, thường dùng để xác định hướng từ trường Trái Đất (la bàn).
- **Ứng dụng**: La bàn, định hướng trong ứng dụng bản đồ.

---

# **4. Cảm biến ánh sáng (Ambient Light Sensor)**
- **Chức năng**: Đo độ sáng xung quanh.
- **Ứng dụng**: Điều chỉnh độ sáng màn hình tự động.

---

# **5. Cảm biến khoảng cách (Proximity Sensor)**
- **Chức năng**: Phát hiện vật thể gần thiết bị, thường sử dụng sóng hồng ngoại.
- **Ứng dụng**: Tắt màn hình khi đưa điện thoại lên tai lúc gọi.

---

# **6. Cảm biến áp suất khí quyển (Barometer)**
- **Chức năng**: Đo áp suất không khí, từ đó tính độ cao so với mực nước biển.
- **Ứng dụng**: Định vị GPS chính xác hơn, đo độ cao khi leo núi.

---

# **7. Microphone**
- **Chức năng**: Thu âm thanh từ môi trường.
- **Ứng dụng**: Ghi âm, nhận diện giọng nói, đo mức độ âm thanh (dB).

---

# **8. GPS (Global Positioning System)**
- **Chức năng**: Cung cấp vị trí địa lý dựa trên vệ tinh.
- **Ứng dụng**: Bản đồ, theo dõi vị trí, ứng dụng thể thao.

---

# **9. Cảm biến nhiệt độ thiết bị (Device Temperature Sensor)**
- **Chức năng**: Đo nhiệt độ bên trong thiết bị.
- **Ứng dụng**: Quản lý nhiệt độ để bảo vệ phần cứng.

---

# **10. Camera**
- **Chức năng**: Thu hình ảnh và video từ môi trường.
- **Ứng dụng**: Chụp ảnh, quét mã QR, nhận diện khuôn mặt.

---

# **11. Cảm biến trọng lực (Gravity Sensor)**
- **Chức năng**: Cung cấp gia tốc do trọng lực dọc theo các trục.
- **Ứng dụng**: Xác định hướng cố định của thiết bị.

---

# **12. Cảm biến vector xoay (Rotation Vector Sensor)**
- **Chức năng**: Đo góc xoay của thiết bị so với mặt phẳng Trái Đất.
- **Ứng dụng**: Game AR/VR, theo dõi chuyển động.

---

Các cảm biến trên đều được cả **iOS** và **Android** hỗ trợ thông qua các API chính thức của hệ thống, mặc dù có thể cách triển khai hoặc quyền truy cập khác nhau giữa hai nền tảng.