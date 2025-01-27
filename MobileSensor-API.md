Dưới đây là danh sách các loại cảm biến (sensor) mà cả **iOS** và **Android** đều cung cấp cho các lập trình viên:

---

# **1. Gia tốc kế (Accelerometer)**
- **Chức năng**: Đo gia tốc tuyến tính dọc theo 3 trục (x, y, z), dùng để phát hiện chuyển động và độ nghiêng.
- **Ứng dụng**: Theo dõi bước đi, nhận diện động tác lắc thiết bị.

Dưới đây là **sample code** sử dụng **Accelerometer** cho cả iOS (Swift) và Android (Kotlin):

### **1. iOS (Swift)**
Sử dụng framework `CoreMotion`.

```swift
import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Kiểm tra nếu accelerometer có sẵn
        if motionManager.isAccelerometerAvailable {
            motionManager.accelerometerUpdateInterval = 0.1 // Cập nhật mỗi 0.1 giây
            
            motionManager.startAccelerometerUpdates(to: OperationQueue.main) { [weak self] data, error in
                guard let data = data, error == nil else { return }
                
                // Lấy giá trị gia tốc (x, y, z)
                let x = data.acceleration.x
                let y = data.acceleration.y
                let z = data.acceleration.z
                
                print("Accelerometer Data - x: \(x), y: \(y), z: \(z)")
                
                // Bạn có thể cập nhật giao diện tại đây
                // self?.label.text = "x: \(x), y: \(y), z: \(z)"
            }
        } else {
            print("Accelerometer không khả dụng.")
        }
    }
}
```

---

### **2. Android (Kotlin)**
Sử dụng `SensorManager` và `SensorEventListener`.

```kotlin
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.TextView

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var accelerometer: Sensor? = null
    private lateinit var textView: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        textView = findViewById(R.id.textView)

        // Khởi tạo SensorManager và lấy accelerometer
        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
    }

    override fun onResume() {
        super.onResume()
        // Đăng ký lắng nghe cảm biến
        accelerometer?.also { acc ->
            sensorManager.registerListener(this, acc, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        // Hủy đăng ký khi không cần lắng nghe
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_ACCELEROMETER) {
            val x = event.values[0] // Giá trị trục x
            val y = event.values[1] // Giá trị trục y
            val z = event.values[2] // Giá trị trục z
            
            textView.text = "Accelerometer Data - x: $x, y: $y, z: $z"
            println("Accelerometer Data - x: $x, y: $y, z: $z")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {
        // Không cần xử lý trong ví dụ này
    }
}
```

---

### **Hướng dẫn cài đặt thêm**
#### **iOS**:
- Thêm `Privacy - Motion Usage Description` vào tệp `Info.plist` để giải thích lý do sử dụng cảm biến chuyển động.

```xml
<key>NSMotionUsageDescription</key>
<string>Ứng dụng cần sử dụng Accelerometer để đo chuyển động.</string>
```

#### **Android**:
- Đảm bảo rằng thiết bị của bạn có cảm biến Accelerometer.
- Bạn không cần quyền đặc biệt để sử dụng Accelerometer trên Android.

---

Với code này, bạn có thể bắt đầu nhận dữ liệu gia tốc trên cả hai nền tảng! 🎉

---

# **2. Con quay hồi chuyển (Gyroscope)**
- **Chức năng**: Đo tốc độ góc quanh 3 trục, giúp cải thiện độ chính xác của dữ liệu chuyển động.
- **Ứng dụng**: Game thực tế ảo (AR/VR), điều hướng 3D.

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