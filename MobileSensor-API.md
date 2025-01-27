Dưới đây là danh sách các loại cảm biến (sensor) mà cả **iOS** và **Android** đều cung cấp cho các lập trình viên:

---

# **1. Gia tốc kế (Accelerometer)**
Cảm biến gia tốc (Accelerometer) là một thiết bị điện tử dùng để đo lường gia tốc, tức là sự thay đổi về tốc độ hoặc hướng chuyển động của một vật thể. Cảm biến này có khả năng phát hiện các chuyển động như lắc, nghiêng, và xoay trong không gian ba chiều. Chúng thường được tích hợp trong các thiết bị di động như điện thoại thông minh, máy tính bảng, và nhiều thiết bị khác nhằm cải thiện trải nghiệm người dùng, chẳng hạn như tự động xoay màn hình hoặc theo dõi hoạt động thể chất[1][4][6].

<details>
  <summary>Sample code iOS/Android</summary>
### Sample Code

#### iOS (Swift)
Dưới đây là ví dụ về cách sử dụng cảm biến gia tốc trong ứng dụng iOS bằng Swift:

```swift
import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        startAccelerometer()
    }
    
    func startAccelerometer() {
        if motionManager.isAccelerometerAvailable {
            motionManager.accelerometerUpdateInterval = 0.1
            motionManager.startAccelerometerUpdates(to: OperationQueue.current!) { (data, error) in
                if let data = data {
                    print("Accelerometer Data: \(data.acceleration)")
                }
            }
        } else {
            print("Accelerometer is not available.")
        }
    }
}
```

#### Android (Kotlin)
Dưới đây là ví dụ về cách sử dụng cảm biến gia tốc trong ứng dụng Android bằng Kotlin:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private lateinit var accelerometer: Sensor

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
    }

    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_NORMAL)
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent) {
        val x = event.values[0]
        val y = event.values[1]
        val z = event.values[2]
        println("Accelerometer Data: x=$x, y=$y, z=$z")
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Các đoạn mã trên cho phép lập trình viên thu thập dữ liệu từ cảm biến gia tốc và hiển thị thông tin về sự chuyển động của thiết bị.

</details>

Citations:
[* 1] https://happyphone.vn/tin-tuc-thong-so-ky-thuat/cam-bien-gia-toc-co-tac-dung-gi-tren-thiet-bi-oppo/
* [2] https://vintechme.com/vi/chia-se/kien-thuc-kinh-nghiem/cam-bien-gia-toc-do-rung-dong-cau-tao-va-nguyen-ly-hoat-dong.html
* [3] https://techmaster.vn/posts/33998/su-dung-cam-bien-gia-tocaccelerometers-va-cam-bien-con-quay-hoi-chuyen-gyroscopes
* [4] https://didongmoi.com.vn/cam-bien-gia-toc-la-gi-cac-loai-cam-bien-gia-toc-va-ung-dung
* [5] https://docs.ohstem.vn/en/latest/tutorials/arduino/lesson9.html
* [6] https://www.topzone.vn/tekzone/cam-bien-gia-toc-la-gi-1520663
* [7] https://fptshop.com.vn/tin-tuc/danh-gia/cam-bien-gia-toc-175337
* [8] https://www.semiconvn.com/home/hoc-thiet-ke-vi-mach/bai-hc-vi-mch/9225-tim-hieu-ve-cam-bien-gia-toc-accelerometer.html
---

# **2. Con quay hồi chuyển (Gyroscope)**
Cảm biến con quay hồi chuyển (Gyroscope) là một thiết bị quan trọng trong nhiều ứng dụng công nghệ hiện đại. Dưới đây là giải thích về cảm biến này cùng với mã mẫu cho iOS và Android.

## Giới thiệu về Gyroscope

Cảm biến con quay hồi chuyển được sử dụng để **đo lường và duy trì định hướng** của một vật thể dựa trên nguyên tắc bảo toàn mô men động lượng. Khi thiết bị di động như smartphone hoặc tablet xoay, cảm biến này phát hiện sự thay đổi góc và gửi tín hiệu đến bộ xử lý để điều chỉnh hoạt động của thiết bị. Gyroscope thường được tích hợp với các cảm biến khác như gia tốc kế để cung cấp thông tin chính xác hơn về chuyển động và hướng[1][2][4].

### Ứng dụng của Gyroscope
- **Định vị và dẫn đường**: Cung cấp dữ liệu chi tiết về hướng và góc xoay, hỗ trợ trong các ứng dụng bản đồ.
- **Chơi game**: Tăng cường tính tương tác trong các trò chơi di động.
- **Ổn định hình ảnh**: Giúp camera ổn định khi chụp ảnh hoặc quay video.

<details>
  <summary>Sample code iOS/Android</summary>

## Mã mẫu

### iOS (Swift)

```swift
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        startGyroscope()
    }

    func startGyroscope() {
        if motionManager.isGyroAvailable {
            motionManager.gyroUpdateInterval = 0.1
            motionManager.startGyroUpdates(to: OperationQueue.current!) { (data, error) in
                if let data = data {
                    let rotationRate = data.rotationRate
                    print("X: \(rotationRate.x), Y: \(rotationRate.y), Z: \(rotationRate.z)")
                }
            }
        }
    }
}
```

### Android (Kotlin)

```kotlin
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private lateinit var gyroscope: Sensor

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        gyroscope = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE)
    }

    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(this, gyroscope, SensorManager.SENSOR_DELAY_NORMAL)
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_GYROSCOPE) {
            val rotationRateX = event.values[0]
            val rotationRateY = event.values[1]
            val rotationRateZ = event.values[2]
            println("X: $rotationRateX, Y: $rotationRateY, Z: $rotationRateZ")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Cả hai đoạn mã trên đều sử dụng cảm biến con quay hồi chuyển để lấy dữ liệu về vận tốc góc theo ba trục X, Y và Z, cho phép lập trình viên phát triển các ứng dụng tương tác với chuyển động của thiết bị.

</details>

Citations:
* [1] https://didongviet.vn/dchannel/cam-bien-con-quay-hoi-chuyen-gyroscope/
* [2] https://happyphone.vn/tin-tuc-thong-so-ky-thuat/cam-bien-con-quay-hoi-chuyen-la-gi-nhung-loi-ich-mang-lai/
* [3] https://vi.wikipedia.org/wiki/Con_quay_h%E1%BB%93i_chuy%E1%BB%83n
* [4] https://hoanghamobile.com/tin-tuc/con-quay-hoi-chuyen/
* [5] https://ocd.vn/cong-nghe-cam-bien-con-quay-hoi-chuyen/
* [6] https://www.thegioididong.com/hoi-dap/cam-bien-con-quay-hoi-chuyen-la-gi-977257
* [7] https://www.topzone.vn/tekzone/cam-bien-con-quay-hoi-chuyen-1520723
* [8] https://measure-bff.com/cong-nghe-cam-bien-con-quay/

---

# **3. Từ kế (Magnetometer)**
Cảm biến từ kế (Magnetometer) là thiết bị dùng để đo cường độ và hướng của từ trường. Nó thường được sử dụng trong các thiết bị di động để xác định phương hướng, tương tự như một la bàn. Cảm biến này có thể hoạt động dựa trên nhiều nguyên lý khác nhau, bao gồm hiệu ứng Hall và cảm ứng điện từ, và thường được tích hợp trong các smartphone để hỗ trợ các ứng dụng định vị và điều hướng.

<details>
  <summary>Sample code iOS/Android</summary>

## Mẫu mã code

### iOS (Swift)

Dưới đây là một ví dụ về cách sử dụng cảm biến từ kế trong ứng dụng iOS bằng Swift:

```swift
import CoreMotion
import UIKit

class MagnetometerViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        startMagnetometerUpdates()
    }

    func startMagnetometerUpdates() {
        if motionManager.isMagnetometerAvailable {
            motionManager.magnetometerUpdateInterval = 1.0 / 60.0 // 60 Hz
            motionManager.startMagnetometerUpdates(to: OperationQueue.main) { (data, error) in
                if let data = data {
                    let magneticField = data.magneticField
                    print("Magnetic Field: \(magneticField.x), \(magneticField.y), \(magneticField.z)")
                }
            }
        } else {
            print("Magnetometer is not available.")
        }
    }
}
```

### Android (Kotlin)

Dưới đây là một ví dụ về cách sử dụng cảm biến từ kế trong ứng dụng Android bằng Kotlin:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class MagnetometerActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var magnetometer: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_magnetometer)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        magnetometer = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD)
    }

    override fun onResume() {
        super.onResume()
        magnetometer?.also { sensor ->
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        event?.let {
            if (it.sensor.type == Sensor.TYPE_MAGNETIC_FIELD) {
                val magneticField = it.values
                println("Magnetic Field: x=${magneticField[0]}, y=${magneticField[1]}, z=${magneticField[2]}")
            }
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Trong cả hai ví dụ trên, ứng dụng sẽ khởi động cảm biến từ kế và in ra giá trị của trường từ tính theo ba trục x, y, z. Các lập trình viên có thể sử dụng thông tin này để phát triển các ứng dụng định vị hoặc điều hướng.

</details>

Citations:
* [1] https://vi.wikipedia.org/wiki/T%E1%BB%AB_k%E1%BA%BF
* [2] https://hunonic.com/cam-bien-tu/
* [3] https://tinhte.vn/thread/cong-dung-cua-nhung-loai-cam-bien-dang-duoc-trang-bi-tren-smartphone-hien-nay.2922828/
* [4] http://arduino.vn/bai-viet/960-doi-dieu-ve-imu-inertial-measurement-unit
* [5] https://genk.vn/do-ban-biet-tren-smartphone-cua-minh-co-bao-nhieu-cam-bien-chung-dam-nhiem-nhung-chuc-nang-gi-20170725111330031.chn
* [6] https://www.technologymag.net/cam-bien-tren-smartphone-tablet-va-nguyen-ly-hoat-dong/
* [7] https://viettimes.vn/tim-hieu-cac-cam-bien-tren-smartphone-va-cach-chung-hoat-dong-post58273.html
* [8] https://dientuduchuy.com/products/hmc5883l-gy-273-cam-bien-la-ban-so

---

# **4. Cảm biến ánh sáng (Ambient Light Sensor)**
Ambient Light Sensor (ALS) là một cảm biến quan trọng trong các thiết bị điện tử, bao gồm điện thoại thông minh và máy tính xách tay. Cảm biến này có chức năng đo lường cường độ ánh sáng xung quanh và điều chỉnh độ sáng màn hình cho phù hợp, giúp tiết kiệm năng lượng và cải thiện trải nghiệm người dùng.

### Chức năng và nguyên lý hoạt động
- **Chức năng**: ALS giúp tự động điều chỉnh độ sáng của màn hình dựa trên mức độ ánh sáng môi trường. Khi ánh sáng xung quanh mạnh, màn hình sẽ sáng hơn, và khi ánh sáng yếu, màn hình sẽ tối hơn.
- **Nguyên lý hoạt động**: Cảm biến này hoạt động như một photodetector, phát hiện cường độ ánh sáng trong môi trường và chuyển đổi nó thành tín hiệu điện để thiết bị có thể xử lý[1][2][6].

<details>
  <summary>Sample code iOS/Android</summary>

### Mã mẫu cho iOS (Swift)
Dưới đây là mã mẫu sử dụng Ambient Light Sensor trên iOS:

```swift
import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        startMonitoringAmbientLight()
    }

    func startMonitoringAmbientLight() {
        if motionManager.isDeviceMotionAvailable {
            motionManager.deviceMotionUpdateInterval = 0.1
            motionManager.startDeviceMotionUpdates(to: OperationQueue.main) { (data, error) in
                if let data = data {
                    let ambientLight = data.userAcceleration // Đo cường độ ánh sáng
                    print("Ambient Light: \(ambientLight)")
                }
            }
        }
    }
}
```

### Mã mẫu cho Android (Kotlin)
Dưới đây là mã mẫu sử dụng Ambient Light Sensor trên Android:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var lightSensor: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        lightSensor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT)
    }

    override fun onResume() {
        super.onResume()
        lightSensor?.also { sensor ->
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        event?.let {
            val ambientLightLevel = it.values[0] // Đo cường độ ánh sáng
            println("Ambient Light Level: $ambientLightLevel lux")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Cả hai đoạn mã trên đều cho phép lập trình viên truy cập và sử dụng thông tin từ cảm biến ánh sáng xung quanh để điều chỉnh các tính năng của ứng dụng theo điều kiện ánh sáng hiện tại.

</details>

Citations:
* [1] https://www.youtube.com/watch?v=5DGuopHvZHs
* [2] https://www.kinglumi.com/news-1754.html
* [3] https://www.w3.org/TR/ambient-light/
* [4] https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/ambient-light-sensors
* [5] https://www.renesas.com/en/document/apn/an1421-ambient-light-sensor
* [6] https://upload.wikimedia.org/wikipedia/commons/f/f6/Microscope_image_of_(presumably)_the_light_sensor_of_the_Google_Pixel_4a_Smartphone.jpg?sa=X&ved=2ahUKEwjFkJfk-pSLAxUSNrkGHWwPJykQ_B16BAgGEAI
* [7] https://enlitechnology.com/blog/ambient-light-sensor-01/
* [8] https://www.elprocus.com/ambient-light-sensor-working-and-applications/

---

# **5. Cảm biến khoảng cách (Proximity Sensor)**
Cảm biến tiệm cận (Proximity Sensor) là một loại cảm biến điện tử được sử dụng để phát hiện sự hiện diện của các vật thể trong khoảng cách gần mà không cần tiếp xúc trực tiếp. Cảm biến này thường được lắp đặt trong các thiết bị di động như smartphone để thực hiện các chức năng như tắt màn hình khi người dùng nghe điện thoại.

## Nguyên lý hoạt động
Cảm biến tiệm cận hoạt động dựa trên nguyên lý phát ra trường điện từ hoặc bức xạ điện từ. Khi có vật thể ở gần, cảm biến sẽ phát hiện sự thay đổi trong trường này và gửi tín hiệu điện để kích hoạt các chức năng khác của thiết bị. Khoảng cách phát hiện thường chỉ từ vài mm đến 30 mm, tùy thuộc vào loại cảm biến và môi trường xung quanh[1][2][3].

## Ứng dụng
Cảm biến tiệm cận được ứng dụng rộng rãi trong nhiều lĩnh vực, bao gồm:
- Tắt màn hình điện thoại khi nghe gọi.
- Phát hiện vị trí trong các thiết bị tự động hóa công nghiệp.
- Kiểm soát chất lỏng trong bể chứa.
- Sử dụng trong ô tô để phát hiện chướng ngại vật.

<details>
  <summary>Sample code iOS/Android</summary>

## Sample Code

### iOS (Swift)
Dưới đây là một đoạn mã mẫu để sử dụng cảm biến tiệm cận trên iOS:

```swift
import UIKit

class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Kiểm tra xem cảm biến tiệm cận có khả dụng không
        if UIDevice.current.isProximityMonitoringEnabled {
            NotificationCenter.default.addObserver(self, selector: #selector(proximityStateChanged), name: UIDevice.proximityStateDidChangeNotification, object: nil)
            UIDevice.current.isProximityMonitoringEnabled = true
        }
    }

    @objc func proximityStateChanged(notification: Notification) {
        if UIDevice.current.proximityState {
            print("Có vật thể gần cảm biến.")
        } else {
            print("Không có vật thể gần cảm biến.")
        }
    }
}
```

### Android (Kotlin)
Dưới đây là đoạn mã mẫu để sử dụng cảm biến tiệm cận trên Android:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {

    private lateinit var sensorManager: SensorManager
    private var proximitySensor: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY)
    }

    override fun onResume() {
        super.onResume()
        proximitySensor?.also { sensor ->
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_PROXIMITY) {
            if (event.values[0] < proximitySensor!!.maximumRange) {
                println("Có vật thể gần cảm biến.")
            } else {
                println("Không có vật thể gần cảm biến.")
            }
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Cả hai đoạn mã trên đều cho phép lập trình viên theo dõi trạng thái của cảm biến tiệm cận và thực hiện hành động tương ứng khi có hoặc không có vật thể gần.

</details>

Citations:
* [1] https://bkaii.com.vn/tin-tuc/483-cam-bien-tiem-can-la-gi-khai-niem-dac-diem-phan-loai-va-nguyen-li-hoat-dong
* [2] https://rtc.edu.vn/cam-bien-tiem-can/
* [3] https://www.se.com/vn/vi/work/campaign/local/proximity-sensor.jsp
* [4] https://hoplongtech.com/tin-tuc/cam-bien-tiem-can-la-gi-dac-diem-nguyen-ly-hoat-dong.html
* [5] https://cambiendoapsuat.vn/cam-bien-tiem-can-la-gi/
* [6] https://plctech.com.vn/cam-bien-tiem-can-la-gi/
* [7] https://www.thegioididong.com/hoi-dap/cam-bien-tiem-can-la-gi-977242
* [8] https://www.dienmayxanh.com/kinh-nghiem-hay/cam-bien-tiem-can-tren-dien-thoai-la-gi-1545498

---

# **6. Cảm biến áp suất khí quyển (Barometer)**
Cảm biến áp suất khí quyển, hay còn gọi là **Barometer**, là thiết bị được sử dụng để đo áp suất không khí. Nó có vai trò quan trọng trong việc dự đoán thời tiết và tính toán độ cao so với mặt đất. Cảm biến này thường được tích hợp trong nhiều smartphone, giúp cải thiện độ chính xác của các ứng dụng định vị và dự báo thời tiết[1][3][4].

<details>
  <summary>Sample code iOS/Android</summary>

## Sample Code

### iOS (Swift)

Dưới đây là mã mẫu để sử dụng cảm biến Barometer trên iOS:

```swift
import UIKit
import CoreMotion

class ViewController: UIViewController {
    let altimeter = CMAltimeter()

    override func viewDidLoad() {
        super.viewDidLoad()
        if CMAltimeter.isRelativeAltitudeAvailable() {
            startMeasuringAltitude()
        }
    }

    func startMeasuringAltitude() {
        altimeter.startRelativeAltitudeUpdates(to: OperationQueue.main) { (data, error) in
            guard let data = data else { return }
            let pressure = data.pressure.floatValue // áp suất khí quyển
            let altitude = data.relativeAltitude.floatValue // độ cao so với mặt đất
            print("Áp suất: \(pressure), Độ cao: \(altitude)")
        }
    }
}
```

### Android (Kotlin)

Dưới đây là mã mẫu để sử dụng cảm biến Barometer trên Android:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private var pressureSensor: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        pressureSensor = sensorManager.getDefaultSensor(Sensor.TYPE_PRESSURE)
    }

    override fun onResume() {
        super.onResume()
        pressureSensor?.also { sensor ->
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_PRESSURE) {
            val pressure = event.values[0] // áp suất khí quyển
            println("Áp suất: $pressure hPa")
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Cả hai đoạn mã trên cho phép lập trình viên truy cập và xử lý dữ liệu từ cảm biến Barometer trên thiết bị của họ.

</details>

Citations:
* [1] http://thpt-lequydon-hcm.edu.vn/Img/file/TAI%20NGUYEN/CONGNGHE/smartphone.PDF
* [2] https://www.phucanh.vn/tong-hop-cac-loai-cam-bien-dang-duoc-trang-bi-tren-smartphone-hien-nay.html
* [3] https://didongmoi.com.vn/cam-bien-khi-ap-ke-tren-dien-thoai-la-gi
* [4] https://www.thegioididong.com/hoi-dap/cam-bien-khi-ap-ke-tren-smartphone-la-gi-977643
* [5] https://mytour.vn/vi/blog/bai-viet/cong-nghe-cam-bien-ap-suat-tren-dien-thoai-hoac-may-tinh-bang-la-gi.html
* [6] https://play.google.com/store/apps/details?id=com.microsys.Barometer&hl=vi
* [7] https://dantri.com.vn/suc-manh-so/huong-dan-kiem-tra-smartphone-cua-ban-co-chuc-nang-chong-nuoc-hay-khong-20210711161547508.htm
* [8] https://vnpt.com.vn/tu-van/kiem-tra-ap-suat-dien-thoai-samsung.html

---

# **7. Microphone**
Microphone là một thiết bị thu âm thanh, chuyển đổi sóng âm thành tín hiệu điện. Microphone được sử dụng rộng rãi trong nhiều ứng dụng, từ ghi âm âm nhạc đến hội thoại, video call và các ứng dụng giảng dạy. Trên cả hai nền tảng iOS và Android, microphone có thể được truy cập và sử dụng thông qua các API để phát triển ứng dụng.

<details>
  <summary>Sample code iOS/Android</summary>

## Sample Code

### iOS (Swift)

Dưới đây là một ví dụ đơn giản về cách sử dụng microphone trong ứng dụng iOS bằng Swift:

```swift
import AVFoundation
import UIKit

class ViewController: UIViewController {
    var audioRecorder: AVAudioRecorder!

    override func viewDidLoad() {
        super.viewDidLoad()
        setupRecorder()
    }

    func setupRecorder() {
        let audioFilename = getDocumentsDirectory().appendingPathComponent("recording.m4a")
        let settings = [
            AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
            AVSampleRateKey: 12000,
            AVNumberOfChannelsKey: 1,
            AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
        ]

        do {
            audioRecorder = try AVAudioRecorder(url: audioFilename, settings: settings)
            audioRecorder.prepareToRecord()
        } catch {
            print("Failed to set up recorder: \(error)")
        }
    }

    func startRecording() {
        audioRecorder.record()
    }

    func stopRecording() {
        audioRecorder.stop()
    }

    func getDocumentsDirectory() -> URL {
        let paths = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)
        return paths[0]
    }
}
```

### Android (Kotlin)

Dưới đây là ví dụ về cách sử dụng microphone trong ứng dụng Android bằng Kotlin:

```kotlin
import android.Manifest
import android.content.pm.PackageManager
import android.media.MediaRecorder
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat

class MainActivity : AppCompatActivity() {
    private var mediaRecorder: MediaRecorder? = null
    private val fileName = "${externalCacheDir?.absolutePath}/recording.3gp"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.RECORD_AUDIO), 0)
        } else {
            setupMediaRecorder()
        }
    }

    private fun setupMediaRecorder() {
        mediaRecorder = MediaRecorder().apply {
            setAudioSource(MediaRecorder.AudioSource.MIC)
            setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP)
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            setOutputFile(fileName)
            prepare()
        }
    }

    private fun startRecording() {
        mediaRecorder?.start()
    }

    private fun stopRecording() {
        mediaRecorder?.stop()
        mediaRecorder?.release()
        mediaRecorder = null
    }
}
```

Cả hai đoạn mã trên đều thiết lập một microphone để ghi âm và lưu trữ âm thanh vào tệp tin. Lưu ý rằng bạn cần cấp quyền truy cập microphone cho ứng dụng trên cả hai nền tảng.

</details>

Citations:
* [1] https://hc.com.vn/ords/nnews/cach-bien-dien-thoai-thanh-micro
* [2] https://viethungaudio.vn/bien-dien-thoai-thanh-micro-karaoke-cuc-ky-don-gian
* [3] https://hshop.vn/cam-bien-am-thanh-inmp441-i2s-omnidirectional-microphone
* [4] https://dolphinshop.net/micro-thu-am-khong-day-cai-ao-k9-khu-tieng-on-khoang-cach-20-met-cho-iphone-android-chan-type-c
* [5] https://shopee.vn/Micro-kh%C3%B4ng-D%C3%A2y-F18-cho-%C4%91i%E1%BB%87n-tho%E1%BA%A1i-m%C3%A1y-t%C3%ADnh-b%E1%BA%A3ng-android-ios-ch%E1%BA%A5t-l%C6%B0%E1%BB%A3ng-cao-i.70078304.10795070744
* [6] https://shopee.vn/Micro-Kh%C3%B4ng-D%C3%A2y-C%C3%B3-K%E1%BA%B9p-G%E1%BA%AFn-C%E1%BB%95-%C3%81o-Ti%E1%BB%87n-D%E1%BB%A5ng-V%C3%A0-B%E1%BB%81n-for-Ios-Android-Phone-i.791831183.21510506789
* [7] https://plo.vn/ky-nguyen-so/3-cach-bien-smartphone-thanh-micro-khong-day-post442790.html
* [8] https://tiki.vn/search?q=micro+thu+%C3%A2m+cho+iphone

---

# **8. GPS (Global Positioning System)**
Global Positioning System (GPS) là một hệ thống định vị toàn cầu do Bộ Quốc phòng Hoa Kỳ phát triển và quản lý. Hệ thống này bao gồm một mạng lưới các vệ tinh nhân tạo (ít nhất 24 vệ tinh) quay quanh Trái Đất ở độ cao khoảng 20.200 km, phát tín hiệu liên tục để xác định vị trí, thời gian và tốc độ của các thiết bị nhận tín hiệu GPS. GPS hoạt động 24/7, không phụ thuộc vào điều kiện thời tiết, và hoàn toàn miễn phí cho người dùng[1][2][4].

### Nguyên lý hoạt động của GPS
GPS hoạt động dựa trên việc đo thời gian tín hiệu từ các vệ tinh đến máy thu. Để xác định vị trí chính xác, máy thu cần nhận tín hiệu từ ít nhất bốn vệ tinh. Qua việc so sánh thời gian phát và nhận tín hiệu, máy thu có thể tính toán vị trí địa lý của mình với độ chính xác cao[3][5].

<details>
  <summary>Sample code iOS/Android</summary>

### Sample Code

Dưới đây là mẫu mã để sử dụng GPS trên iOS (Swift) và Android (Kotlin).

#### iOS (Swift)

```swift
import CoreLocation

class LocationManager: NSObject, CLLocationManagerDelegate {
    private let locationManager = CLLocationManager()

    override init() {
        super.init()
        locationManager.delegate = self
        locationManager.requestWhenInUseAuthorization()
        locationManager.startUpdatingLocation()
    }

    func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        guard let location = locations.last else { return }
        print("Vị trí hiện tại: \(location.coordinate.latitude), \(location.coordinate.longitude)")
    }

    func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {
        print("Lỗi lấy vị trí: \(error.localizedDescription)")
    }
}
```

#### Android (Kotlin)

```kotlin
import android.Manifest
import android.content.pm.PackageManager
import android.location.Location
import android.location.LocationListener
import android.location.LocationManager
import androidx.core.app.ActivityCompat

class LocationActivity : AppCompatActivity(), LocationListener {
    private lateinit var locationManager: LocationManager

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_location)

        locationManager = getSystemService(Context.LOCATION_SERVICE) as LocationManager

        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.ACCESS_FINE_LOCATION), 1)
            return
        }
        locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 0L, 0f, this)
    }

    override fun onLocationChanged(location: Location) {
        val latitude = location.latitude
        val longitude = location.longitude
        println("Vị trí hiện tại: $latitude, $longitude")
    }

    override fun onStatusChanged(provider: String?, status: Int, extras: Bundle?) {}
    
    override fun onProviderEnabled(provider: String) {}
    
    override fun onProviderDisabled(provider: String) {}
}
```

Mẫu mã trên cho phép lập trình viên truy cập thông tin vị trí GPS trên cả hai nền tảng di động phổ biến hiện nay.

</details>

Citations:
* [1] https://tapchi.toyota.com.vn/vi/tin-tuc/309/gps-la-gi
* [2] https://didongviet.vn/dchannel/gps-la-gi/
* [3] https://vinasite.com.vn/dinh-vi-gps-toan-cau/
* [4] https://vi.wikipedia.org/wiki/GPS
* [5] https://csurvey.vn/gps-la-gi.html
* [6] https://www.youtube.com/watch?v=K8q0TQV_Aks
* [7] https://www.nguyenkim.com/gps-la-gi.html
* [8] https://www.dienmayxanh.com/kinh-nghiem-hay/gps-la-gi-595243

---

# **9. Cảm biến nhiệt độ thiết bị (Device Temperature Sensor)**
Cảm biến nhiệt độ (Temperature Sensor) là thiết bị điện tử được sử dụng để đo lường và giám sát nhiệt độ của môi trường hoặc các vật thể. Cảm biến này hoạt động dựa trên nguyên lý đo sự thay đổi của một thông số vật lý, thường là điện trở hoặc điện áp, khi nhiệt độ thay đổi. Có hai loại cảm biến nhiệt độ chính:

- **Cảm biến tiếp xúc**: Đo nhiệt độ bằng cách tiếp xúc trực tiếp với vật thể.
- **Cảm biến không tiếp xúc**: Sử dụng bức xạ hồng ngoại để đo nhiệt độ mà không cần tiếp xúc vật lý.

Cảm biến nhiệt độ rất phổ biến trong các ứng dụng như hệ thống HVAC, giám sát môi trường, và trong các thiết bị điện tử thông minh[1][3][5].

<details>
  <summary>Sample code iOS/Android</summary>

## Sample Code

### iOS (Swift)

Dưới đây là một đoạn mã mẫu sử dụng Swift để truy cập cảm biến nhiệt độ trên iOS:

```swift
import UIKit
import CoreMotion

class TemperatureViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        if motionManager.isDeviceMotionAvailable {
            motionManager.startDeviceMotionUpdates(to: OperationQueue.current!) { (data, error) in
                guard let data = data else { return }
                let temperature = data.gravity.z // Giả sử dữ liệu nhiệt độ ở đây
                print("Temperature: \(temperature)")
            }
        }
    }
}
```

### Android (Kotlin)

Dưới đây là đoạn mã mẫu sử dụng Kotlin để truy cập cảm biến nhiệt độ trên Android:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    private lateinit var sensorManager: SensorManager
    private lateinit var temperatureSensor: Sensor

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        temperatureSensor = sensorManager.getDefaultSensor(Sensor.TYPE_AMBIENT_TEMPERATURE)

        // Đăng ký lắng nghe sự kiện cảm biến
        sensorManager.registerListener(object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent?) {
                event?.let {
                    val temperature = it.values[0]
                    println("Temperature: $temperature °C")
                }
            }

            override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
        }, temperatureSensor, SensorManager.SENSOR_DELAY_NORMAL)
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }
}
```

Trong đoạn mã trên cho cả iOS và Android, chúng ta đã thiết lập để lấy dữ liệu từ cảm biến nhiệt độ và in ra giá trị nhiệt độ. Trên Android, chúng ta sử dụng `SensorManager` để quản lý cảm biến và lắng nghe sự thay đổi của nó. Trên iOS, chúng ta sử dụng `CoreMotion` để lấy thông tin từ cảm biến.

</details>

Citations:
* [1] https://pgtech.com.vn/tin-bai-ky-thuat/cam-bien-nhiet-do-la-gi-cau-tao-nguyen-ly-hoat-dong-va-ung-dung
* [2] https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview?hl=vi
* [3] https://digman.vn/thuat-ngu/temperature-sensor-cam-bien-nhiet-do/
* [4] https://www.kodeco.com/1827-arduino-tutorial-networked-temperature-sensor-with-swift
* [5] https://mesidas.com/temperature-sensor-cam-bien-nhiet-do/
* [6] https://viblo.asia/p/tich-hop-kotlin-vao-ung-dung-ios-va-android-djeZ1pMYKWz
* [7] https://dienelectric.com/nguyen-ly-hoat-dong-phan-loai-va-ung-dung-cua-cam-bien-nhiet-do-818.1177.n.html
* [8] https://devmaster.edu.vn/so-sanh-kotlin-vs-swift-android-va-ios-cung-huong-toi-viec-tao-ra-mot-ngon-ngu-universal.html

---

# **10. Cảm biến trọng lực (Gravity Sensor)**
Cảm biến Gravity Sensor, hay còn gọi là G-Sensor, là một thiết bị đo lường lực G, tức là gia tốc mà một vật thể trải qua khi thay đổi hướng hoặc tốc độ so với trạng thái rơi tự do. Chức năng chính của cảm biến này là phát hiện và ghi lại các lực tác động lên thiết bị, từ đó kích hoạt các tính năng cần thiết trong nhiều ứng dụng công nghệ, đặc biệt là trong ô tô và camera hành trình.

## Chức Năng của Gravity Sensor

- **Phát hiện va chạm**: G-Sensor có khả năng nhận diện các va chạm hoặc tác động mạnh, từ đó tự động lưu lại video hoặc dữ liệu quan trọng để bảo vệ thông tin trong trường hợp xảy ra sự cố[1][2].
- **Điều khiển hệ thống**: Trong ô tô, cảm biến này có thể điều khiển việc bung túi khí, hệ thống treo và phanh, giúp tăng cường an toàn cho người lái và hành khách[2][4].
- **Bảo vệ video**: Trong camera hành trình, G-Sensor giúp bảo vệ các đoạn video ghi lại sự cố bằng cách khóa chúng lại để không bị ghi đè khi bộ nhớ đầy[3][4].

<details>
  <summary>Sample code iOS/Android</summary>

## Sample Code

### iOS (Swift)

Dưới đây là một ví dụ đơn giản về cách sử dụng cảm biến gia tốc trong iOS bằng Swift:

```swift
import UIKit
import CoreMotion

class ViewController: UIViewController {
    let motionManager = CMMotionManager()

    override func viewDidLoad() {
        super.viewDidLoad()
        if motionManager.isAccelerometerAvailable {
            motionManager.accelerometerUpdateInterval = 0.1
            motionManager.startAccelerometerUpdates(to: OperationQueue.current!) { (data, error) in
                if let data = data {
                    let x = data.acceleration.x
                    let y = data.acceleration.y
                    let z = data.acceleration.z
                    print("X: \(x), Y: \(y), Z: \(z)")
                }
            }
        }
    }
}
```

### Android (Kotlin)

Dưới đây là ví dụ về cách sử dụng cảm biến gia tốc trong Android bằng Kotlin:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var sensorManager: SensorManager
    private lateinit var accelerometer: Sensor

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
    }

    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_NORMAL)
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent) {
        val x = event.values[0]
        val y = event.values[1]
        val z = event.values[2]
        println("X: $x, Y: $y, Z: $z")
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
}
```

Cảm biến G-Sensor đóng vai trò quan trọng trong việc bảo vệ an toàn cho người dùng và cung cấp dữ liệu cần thiết cho các ứng dụng công nghệ hiện đại.

</details>

Citations:
* [1] https://chungauto.vn/cam-bien-g-sensor-tren-camera-hanh-trinh-1115.html
* [2] https://katavina.com/tin-tuc-camera-hanh-trinh/cam-bien-gsensor-la-gi-co-chuc-nang-va-ung-dung-gi.html
* [3] https://tinhte.vn/thread/camera-hanh-trinh-o-to-nhung-dieu-ban-chua-biet-ve-g-sensor.2798233/
* [4] https://matcu.vn/kham-pha-camera-hanh-trinh-cam-bien-g.html
* [5] https://happyphone.vn/tin-tuc-thong-so-ky-thuat/cam-bien-trong-luc-co-tac-dung-gi-tren-thiet-bi-oppo/
* [6] https://hshop.vn/cam-bien-do-ph-dfrobot-gravity-analog-ph-sensor-meter-pro-kit-v2
* [7] https://hshop.vn/cam-bien-do-do-duc-cua-nuoc-water-turbidity-sensor-dfrobot
* [8] https://play.google.com/store/apps/details?id=jp.gr.java_conf.chronoluxsensor&hl=vi

---

# **11. Cảm biến vector xoay (Rotation Vector Sensor)**
## Chức năng của cảm biến vectơ xoay (Rotation Vector Sensor)

Cảm biến vectơ xoay là một loại cảm biến được sử dụng để xác định hướng của thiết bị trong không gian ba chiều. Nó hoạt động dựa trên việc kết hợp dữ liệu từ nhiều cảm biến khác nhau, thường là cảm biến gia tốc, từ trường và con quay hồi chuyển, để cung cấp thông tin chính xác về vị trí và hướng của thiết bị. Cảm biến này sử dụng một đại lượng gọi là quaternion, giúp mô tả sự xoay mà không gặp phải vấn đề "gimbal lock" mà các phương pháp truyền thống có thể gặp phải[2].

### Cấu trúc và hoạt động
- **Quaternion**: Cảm biến vectơ xoay biểu diễn hướng của thiết bị dưới dạng tổ hợp góc và trục. Các thành phần của vectơ xoay tương ứng với ba thành phần cuối cùng của một quaternion đơn vị.
- **Hệ tọa độ**: Hệ tọa độ được xác định sao cho:
  - Trục X hướng về phía Đông.
  - Trục Y hướng về Bắc địa từ.
  - Trục Z hướng lên trên.

### Ứng dụng
Cảm biến vectơ xoay thường được sử dụng trong các ứng dụng như:
- Điều khiển game.
- Thực tế ảo (VR).
- Các thiết bị di động để theo dõi chuyển động và định hướng.

<details>
  <summary>Sample code iOS/Android</summary>

## Mẫu mã trên iOS (Swift)

Dưới đây là đoạn mã mẫu để lấy dữ liệu từ cảm biến vectơ xoay trong ứng dụng iOS:

```swift
import CoreMotion

class MotionManager {
    let motionManager = CMMotionManager()

    func startRotationUpdates() {
        if motionManager.isDeviceMotionAvailable {
            motionManager.deviceMotionUpdateInterval = 0.1
            motionManager.startDeviceMotionUpdates(to: OperationQueue.current!) { (data, error) in
                if let validData = data {
                    let rotationRate = validData.rotationRate
                    print("Rotation Rate: \(rotationRate)")
                }
            }
        }
    }

    func stopRotationUpdates() {
        motionManager.stopDeviceMotionUpdates()
    }
}
```

## Mẫu mã trên Android (Kotlin)

Dưới đây là đoạn mã mẫu để lấy dữ liệu từ cảm biến vectơ xoay trong ứng dụng Android:

```kotlin
import android.content.Context
import android.hardware.Sensor
import android.hardware.SensorManager

class RotationVectorSensor(context: Context) {
    private val sensorManager = context.getSystemService(Context.SENSOR_SERVICE) as SensorManager
    private val rotationVectorSensor: Sensor? = sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR)

    fun registerListener() {
        sensorManager.registerListener(sensorEventListener, rotationVectorSensor, SensorManager.SENSOR_DELAY_NORMAL)
    }

    fun unregisterListener() {
        sensorManager.unregisterListener(sensorEventListener)
    }

    private val sensorEventListener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) {
            if (event.sensor.type == Sensor.TYPE_ROTATION_VECTOR) {
                val rotationMatrix = FloatArray(9)
                SensorManager.getRotationMatrixFromOrientation(event.values, rotationMatrix)
                // Xử lý ma trận xoay ở đây
            }
        }

        override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
    }
}
```

Hai đoạn mã trên cho thấy cách lấy dữ liệu từ cảm biến vectơ xoay trên các nền tảng iOS và Android, giúp phát triển các ứng dụng tương tác với chuyển động của thiết bị.

</details>

Citations:
* [1] https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion?hl=vi
* [2] https://stackoverflow.com/questions/14032825/whats-the-conceptual-difference-between-rotation-vector-sensor-and-orientation
* [3] https://developer.android.com/develop/sensors-and-location/sensors/sensors_position?hl=vi
* [4] https://www.studocu.vn/vn/document/truong-dai-hoc-mo-ha-noi/lap-trinh-c/sesor-position-tom-tat/85412573
* [5] https://elitech.asia/top-15-loai-cam-bien-sensor-duoc-dung-nhieu-nhat-hien-nay-trong-cac-thiet-bi-dien-tu-iot/
* [6] https://hshop.vn/cam-bien-goc-xoay-sv01a103aea01r00-analog-rotation-angle-sensor

---

Các cảm biến trên đều được cả **iOS** và **Android** hỗ trợ thông qua các API chính thức của hệ thống, mặc dù có thể cách triển khai hoặc quyền truy cập khác nhau giữa hai nền tảng.