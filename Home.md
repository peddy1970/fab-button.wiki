[this is my fab button]
Welcome to the fab-button wiki!

package com.example.fabbutton

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.Toast
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        progressBar.progress = 20

        fab.setOnClickListener(){
            progressBar.progress = (progressBar.progress + 5) % 100
           Toast.makeText(this,"FAB clicked",Toast.LENGTH_SHORT).show()

        }
    }
}
