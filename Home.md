Welcome to the kotlin-MVVM-training wiki!

 안드로이드 파편화를 방지하기위한 스플래시 이미지 적용방법. ( 이미지 크기 고정)

레이아웃에 이미지뷰를 생성한후 scaleType 을 fitCenter 을 준다 .
그러하면 화면사이즈가 커져도 아이콘 본연의 크기가 고정이 되어진다.

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    tools:context=".activity.SplashActivity"
    android:orientation="vertical">

    <ImageView

        android:id="@+id/spalsh_image"

        android:layout_width = "wrap_content"

        android:layout_height = "fill_parent"

        android:layout_gravity="center"

        android:scaleType="fitCenter"

        android:src="@drawable/splashscreent"

        />


</LinearLayout>