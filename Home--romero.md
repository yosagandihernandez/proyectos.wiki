package com.example.alumno.juego_gato;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;

public class MainActivity extends AppCompatActivity implements View.OnClickListener {

    int turno, contador;

    EditText et_ganador;

    Button Btn_1, Btn_2, Btn_3, Btn_4, Btn_5, Btn_6, Btn_7, Btn_8, Btn_9;


    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        super.setContentView(R.layout.activity_main);



        Btn_1 = (Button) (findViewById(R.id.Btn_1));
        Btn_2 = (Button) (findViewById(R.id.Btn_2));
        Btn_3 = (Button) (findViewById(R.id.Btn_3));
        Btn_4 = (Button) (findViewById(R.id.Btn_4));
        Btn_5 = (Button) (findViewById(R.id.Btn_5));
        Btn_6 = (Button) (findViewById(R.id.Btn_6));
        Btn_7 = (Button) (findViewById(R.id.Btn_7));
        Btn_8 = (Button) (findViewById(R.id.Btn_8));
        Btn_9 = (Button) (findViewById(R.id.Btn_9));


        Btn_1.setOnClickListener(this);
        Btn_2.setOnClickListener(this);
        Btn_3.setOnClickListener(this);
        Btn_4.setOnClickListener(this);
        Btn_5.setOnClickListener(this);
        Btn_6.setOnClickListener(this);
        Btn_7.setOnClickListener(this);
        Btn_8.setOnClickListener(this);
        Btn_9.setOnClickListener(this);


    }

    @Override
    public void onClick(View v) {
        contador++;
        turno = contador % 2;

        if (turno == 1) { //jugador1
            imprimirLetraXO('x', v);


        } else {//jugador2
            imprimirLetraXO('o', v);

        }
    }//Cierro el OnCLick

                public void imprimirLetraXO ( char letra, View v){


                if (v.getId() == R.id.Btn_1) {
                    Btn_1.setText(letra + "");
                    Btn_1.setEnabled(false);

                }

                else if (v.getId() == R.id.Btn_2) {
                    Btn_2.setText(letra + "");
                    Btn_2.setEnabled(false);

                }


                else if (v.getId() == R.id.Btn_3) {
                    Btn_3.setText(letra + "");
                    Btn_3.setEnabled(false);
                }



                else if (v.getId() == R.id.Btn_4) {
                    Btn_4.setText(letra + "");
                    Btn_4.setEnabled(false);
                }

                else if (v.getId() == R.id.Btn_5) {
                    Btn_5.setText(letra + "");
                    Btn_5.setEnabled(false);
                }


                else if (v.getId() == R.id.Btn_6) {
                    Btn_6.setText(letra + "");
                    Btn_6.setEnabled(false);
                }

                else if (v.getId() == R.id.Btn_7) {
                    Btn_7.setText(letra + "");
                    Btn_7.setEnabled(false);
                }

                else if (v.getId() == R.id.Btn_8) {
                    Btn_8.setText(letra + "");
                    Btn_8.setEnabled(false);
                }




                else if (v.getId() == R.id.Btn_9) {
                    Btn_9.setText(letra + "");
                    Btn_9.setEnabled(false);
                }


            }

*/*/*/*/*/*/*/*/*/*/*/*/*/*/*/*//*/*/*///////////////////////////////////////////////////

<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.alumno.juego_gato.MainActivity">


    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:id="@+id/Ly_1_Fila">

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_1"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_2"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_3"
            android:text=" " />

    </LinearLayout>

    <!-- 1º LinearLayout -->



    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:id="@+id/Ly_2_Fila"
        android:layout_below="@+id/Ly_1_Fila"
        >


        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_4"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_5"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_6"
            android:text=" " />


    </LinearLayout>

    <!-- 2º  LinearLayout-->




    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:id="@+id/Ly_3_Fila"
        android:layout_below="@+id/Ly_2_Fila"
        >


        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_7"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_8"
            android:text=" " />

        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/Btn_9"
            android:text=" " />


    </LinearLayout>

    <!-- 3º  LinearLayout-->




    <LinearLayout
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:id="@+id/Ly_Ganador"
        android:layout_below="@+id/Ly_3_Fila">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="GANADOR" />

        <EditText
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/et_ganador" />


    </LinearLayout>




</RelativeLayout>





