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

