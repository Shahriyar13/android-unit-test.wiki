## **یونیت تست در اندروید**

ابتدا لایبراری های زیر را اضافه کنید:

    //test libraries
    testImplementation 'junit:junit:4.13'
    testImplementation 'org.mockito:mockito-core:3.3.3'


***

* Junit
> .برای نوشتن تست هایی که فقط به جاوا یا کاتلین نیاز دارند و روی خود کامپایلر قابل اجرا هستند و نیازی به هیچ دستگاه دیگر برای اجرای تست ها ندارند
>
> دارای انوتیشن های زیر است:
> 1. @Test
> 1. @Before
> 1. @After


* Mockito
> .برا یاجرای تست های نوشته شده به یک دستگاه نیاز دارند
>
> دارای انوتیشن های زیر است:
> 1. @Mock


***

> برای شروع یک اپلیکیشن جدید بسازید
>
> تمام این مراحل رو به ترتیب انجام بدید و با هم جلو بریم
>
> میخوایم یه اپ ساده درست کنیم که نام و تاریخ تولد و ایمیل رو میگیره و ذخیره میکنه
>
> این رو به صفحه اصلی اضافه کنید 


<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginBottom="16dp"
            android:text="@string/settings_title"
            android:textAppearance="?android:attr/textAppearanceLarge" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="start"
            android:layout_marginTop="16dp"
            android:text="نام"
            android:textAppearance="?android:attr/textAppearanceMedium" />

        <EditText
            android:id="@+id/editTextName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:hint="نام..." />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="start"
            android:layout_marginTop="16dp"
            android:text="تاریخ تولد"
            android:textAppearance="?android:attr/textAppearanceMedium" />

        <DatePicker
            android:id="@+id/datePickerBirthday"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:calendarViewShown="false"
            android:datePickerMode="spinner"
            android:inputType="text|date"
            tools:targetApi="lollipop" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="start"
            android:layout_marginTop="8dp"
            android:text="ایمیل"
            android:textAppearance="?android:attr/textAppearanceMedium" />

        <EditText
            android:id="@+id/editTextEmail"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:hint="ایمیل..."
            android:inputType="textEmailAddress" />

        <LinearLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="16dp"
            android:orientation="horizontal">

            <Button
                android:id="@+id/buttonSave"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_gravity="center_horizontal"
                android:layout_marginEnd="16dp"
                android:layout_marginStart="16dp"
                android:onClick="onSaveClick"
                android:text="ذخیره"
                android:textSize="16sp" />

            <Button
                android:id="@+id/buttonRevert"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_gravity="center_horizontal"
                android:onClick="onRevertClick"
                android:text="پاک کردن"
                android:textSize="16sp" />

        </LinearLayout>

    </LinearLayout>
</ScrollView>



***


کد های صفحه اصلی:



    import android.content.Context
    import android.os.Bundle
    import android.util.Log
    import android.view.View
    import android.widget.Toast
    import androidx.appcompat.app.AppCompatActivity
    import kotlinx.android.synthetic.main.activity_main.*
    import java.util.*

    class MainActivity : AppCompatActivity() {

        companion object {
            // برای استفاده در لاگ ها
            private const val TAG = "MainActivity"
        }

        // برای مدیریت ذخیره کردن متن ها
        private lateinit var mSharedPreferencesHelper: SharedPreferencesHelper

        // برای بررسی درست بودن آدرس ایمیل
        private lateinit var mEmailValidator: EmailValidator

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(R.layout.activity_main)

            // مقداردهی
            mEmailValidator = EmailValidator()
            editTextEmail.addTextChangedListener(mEmailValidator)

            // مقداردهی
            val sharedPreferences = getSharedPreferences(getString(R.string.app_name), Context.MODE_PRIVATE)
            mSharedPreferencesHelper = SharedPreferencesHelper(sharedPreferences)

            // اگر مقداری قبلا ذخیره شده بود نمایش میدهد
            populateUi();
        }

        private fun populateUi() {
            val sharedPreferenceEntry: SharedPreferenceEntry = mSharedPreferencesHelper.getPersonalInfo()

            editTextName.setText(sharedPreferenceEntry.name)
            val dateOfBirth: Calendar = sharedPreferenceEntry.dateOfBirth
            datePickerBirthday.init(
                dateOfBirth.get(Calendar.YEAR), dateOfBirth.get(Calendar.MONTH),
                dateOfBirth.get(Calendar.DAY_OF_MONTH), null
            )
            editTextEmail.setText(sharedPreferenceEntry.email)
        }

        /**
         * وقتی روی دکمه ذخیره کلیک شود این متد صدا زده میشود
         */
        fun onSaveClick(view: View) {
            // Don't save if the fields do not validate.
            if (!mEmailValidator.isValid()) {
                editTextEmail.error = "Invalid email"
                Log.w(TAG, "Not saving personal information: Invalid email")
                return
            }

            // نوشته هارا از ورودی ها بگیر
            val name = editTextName.text.toString()
            val dateOfBirth = Calendar.getInstance()
            dateOfBirth[datePickerBirthday.year, datePickerBirthday.month] = datePickerBirthday.dayOfMonth
            val email = editTextEmail.text.toString()

            // مدل ذخیره سازی بساز
            val sharedPreferenceEntry =
                SharedPreferenceEntry(name, dateOfBirth, email)

            // ذخیره کن و چک کن که ذخیره شده
            val isSuccess: Boolean =
                mSharedPreferencesHelper.savePersonalInfo(sharedPreferenceEntry)
            if (isSuccess) {
                Toast.makeText(this, "Personal information saved", Toast.LENGTH_LONG).show()
                Log.i(TAG, "Personal information saved")
            } else {
                Log.e(TAG, "Failed to write personal information to SharedPreferences")
            }
        }

        /**
         * وقتی روی دکمه پاک کردن کلیک شود این متد صدا زده میشود
         */
        fun onRevertClick(view: View) {
            populateUi()
            Toast.makeText(this, "Personal information reverted", Toast.LENGTH_LONG).show()
            Log.i(TAG, "Personal information reverted")
        }
    }



***


