package com.exemplu.photopicker

import android.net.Uri
import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import android.widget.Toast
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import androidx.documentfile.provider.DocumentFile

class MainActivity : AppCompatActivity() {

    private var selectedPhotos: List<Uri> = emptyList()
    private lateinit var statusText: TextView

    private val pickImagesLauncher =
        registerForActivityResult(ActivityResultContracts.GetMultipleContents()) { uris ->
            selectedPhotos = uris
            statusText.text = "Poze selectate: ${uris.size}"
        }

    private val pickTargetFolderLauncher =
        registerForActivityResult(ActivityResultContracts.OpenDocumentTree()) { folderUri ->
            if (folderUri == null) {
                Toast.makeText(this, "Nu ai ales niciun folder.", Toast.LENGTH_SHORT).show()
                return@registerForActivityResult
            }

            if (selectedPhotos.isEmpty()) {
                Toast.makeText(this, "Selectează întâi pozele.", Toast.LENGTH_SHORT).show()
                return@registerForActivityResult
            }

            val targetDir = DocumentFile.fromTreeUri(this, folderUri)
            if (targetDir == null || !targetDir.canWrite()) {
                Toast.makeText(this, "Nu am drept de scriere în folder.", Toast.LENGTH_SHORT).show()
                return@registerForActivityResult
            }

            var copiedCount = 0
            selectedPhotos.forEachIndexed { index, sourceUri ->
                val outFile = targetDir.createFile("image/jpeg", "poza_${index + 1}.jpg")
                if (outFile != null) {
                    contentResolver.openInputStream(sourceUri)?.use { input ->
                        contentResolver.openOutputStream(outFile.uri)?.use { output ->
                            input.copyTo(output)
                            copiedCount++
                        }
                    }
                }
            }

            Toast.makeText(
                this,
                "Am salvat $copiedCount poze în folderul ales.",
                Toast.LENGTH_LONG
            ).show()
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        statusText = TextView(this).apply {
            text = "Poze selectate: 0"
            textSize = 18f
            setPadding(32, 64, 32, 32)
        }

        val btnSelect = Button(this).apply {
            text = "Alege pozele"
            setOnClickListener { pickImagesLauncher.launch("image/*") }
        }

        val btnSave = Button(this).apply {
            text = "Salvează în folder"
            setOnClickListener { pickTargetFolderLauncher.launch(null) }
        }

        val layout = android.widget.LinearLayout(this).apply {
            orientation = android.widget.LinearLayout.VERTICAL
            setPadding(32, 32, 32, 32)
            addView(statusText)
            addView(btnSelect)
            addView(btnSave)
        }

        setContentView(layout)
    }
}

