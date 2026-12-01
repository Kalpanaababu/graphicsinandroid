
# Ex.No:12 Design an application that draws basic graphical primitives on the screen.


## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to create and design an android application that draws basic graphical primitives on the screen.
Developed by: KALPANAA BABU T M 
Registeration Number : 212224230112
*/
```
## MAINACTIVITY.JAVA :
```

package com.example.shapes;

import android.os.Bundle;
import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Paint;
import android.graphics.Color;
import android.graphics.LinearGradient;
import android.graphics.Shader;
import android.widget.ImageView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    ImageView graphicsView;
    Bitmap bitmap;
    Canvas canvas;
    Paint paint;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        graphicsView = findViewById(R.id.graphicsView);

        bitmap = Bitmap.createBitmap(
                800, 1200, Bitmap.Config.ARGB_8888);

        canvas = new Canvas(bitmap);
        paint = new Paint(Paint.ANTI_ALIAS_FLAG);

        // Light purple background
        canvas.drawColor(Color.rgb(237, 231, 246));

        // Shape titles
        paint.setTextSize(55);
        paint.setColor(Color.rgb(74, 20, 140));
        paint.setStyle(Paint.Style.FILL);
        paint.setFakeBoldText(true);

        canvas.drawText("Circle", 160, 100, paint);
        canvas.drawText("Rectangle", 450, 100, paint);
        canvas.drawText("Square", 160, 650, paint);
        canvas.drawText("Line", 540, 650, paint);

        // Purple gradient circle
        paint.setShader(new LinearGradient(
                100, 150, 400, 520,
                Color.rgb(186, 104, 200),
                Color.rgb(74, 20, 140),
                Shader.TileMode.CLAMP));

        canvas.drawOval(80, 150, 400, 520, paint);

        paint.setShader(null);

        // Deep purple rectangle
        paint.setColor(Color.rgb(103, 58, 183));
        paint.setStyle(Paint.Style.FILL);

        canvas.drawRect(450, 150, 700, 600, paint);

        // Soft purple square
        paint.setColor(Color.rgb(149, 117, 205));
        paint.setStyle(Paint.Style.FILL);

        canvas.drawRect(80, 700, 400, 1050, paint);

        // Bright purple accent line
        paint.setColor(Color.rgb(224, 64, 251));
        paint.setStrokeWidth(12);
        paint.setStyle(Paint.Style.STROKE);

        canvas.drawLine(550, 700, 550, 1050, paint);

        graphicsView.setImageBitmap(bitmap);
    }
}

         
```
## ACTIVITY_MAIN.XML :
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#EDE7F6">


    <View
        android:layout_width="match_parent"
        android:layout_height="55dp"
        android:background="#D1C4E9"/>

    <TextView
        android:id="@+id/topicText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Basic Graphical Primitives"
        android:textSize="20sp"
        android:textStyle="bold"
        android:textColor="#4A148C"
        android:gravity="center"
        android:padding="12dp"
        android:background="#D1C4E9"/>


    <ImageView
        android:id="@+id/graphicsView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:scaleType="fitCenter"
        android:background="#F3E5F5"
        android:contentDescription="Graphics Output"/>

</LinearLayout>

```

## OUTPUT

<img width="1917" height="1136" alt="image" src="https://github.com/user-attachments/assets/5db16482-5580-4161-9f39-841c60f2d52c" />

<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/7c95cb45-f1cc-4ca6-a00b-0285428137a8" />




## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
