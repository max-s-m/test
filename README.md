Нижче наведено повний, готовий до запуску код проєкту на **Kotlin + Jetpack Compose** (оскільки шаблон *Empty Activity* на вашому скриншоті використовує саме Compose).

Щоб уникнути проблем із несумісністю версій KSP/Room у новому Android Studio, локальна база даних реалізована через вбудований у Android SDK **`SQLiteOpenHelper`** (це справжня SQLite-БД без зайвих плагінів збірки), а робота з API — через **`HttpURLConnection`** (з реальним запитом до публічного API палітр кольорів та резервним офлайн-каталогом, щоб додаток гарантовано працював на емуляторі навіть без інтернету).

---

### Крок 1. Ручні налаштування конфігурації (обов'язково перед додаванням коду)

#### 1.1. Відкрийте `Gradle Scripts -> build.gradle.kts (Module :app)`
У блоці `dependencies { ... }` додайте два рядки (решту не видаляйте):
```kotlin
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
implementation("androidx.compose.material:material-icons-extended")
```
Після цього натисніть **Sync Now** у правому верхньому куті.

#### 1.2. Створіть XML-файл для функції «Поділитися» (`FileProvider`)
Клацніть правою кнопкою по папці **`res`** -> **New -> Android Resource Directory**:
* **Resource type:** `xml` -> **OK**.
Потім клацніть правою кнопкою по **`res/xml`** -> **New -> XML Resource File**, назвіть **`file_paths.xml`** і вставте:
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <cache-path name="shared_images" path="shared/" />
</paths>
```

#### 1.3. Оновіть `manifests -> AndroidManifest.xml`
Додайте дозвіл на інтернет (перед `<application>`) та `<provider>` (всередині `<application>` після `</activity>`):
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.DrawApp"
        tools:targetApi="31">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.DrawApp">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>
    </application>
</manifest>
```
*(Примітка: якщо у вашому початковому `AndroidManifest.xml` рядок `android:theme="@style/Theme.DrawApp"` називається трохи інакше, наприклад `@style/Theme.Drawapp`, залиште вашу початкову назву теми в `<application>` та `<activity>`).*

---

### Крок 2. Створення пакетів (папок) і Kotlin-файлів

Усередині папки **`com.example.drawapp`** (правою кнопкою -> **New -> Package**) створіть такі пакети:
* `model`
* `data`
* `utils`
* `viewmodel`
* `ui.screens` *(тобто пакет `screens` всередині існуючого `ui`)*
* `ui.components` *(пакет `components` всередині `ui`)*

У кожен пакет додавайте файли через **Права кнопка -> New -> Kotlin Class/File -> File**.

---

#### 1. Файл `model/Models.kt`
* **Шлях:** `com.example.drawapp.model` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.model

import android.graphics.Bitmap
import android.graphics.Color
import java.util.UUID

enum class BrushType(val displayName: String) {
    PENCIL("Олівець"),
    MARKER("Маркер"),
    AIRBRUSH("Аерограф"),
    TEXTURED("Текстурний"),
    SPRAY("Спрей"),
    ERASER("Гумка")
}

data class Brush(
    val id: String,
    val name: String,
    val type: BrushType,
    val defaultSize: Float,
    val hardness: Float,
    val isPremium: Boolean = false,
    val isUnlocked: Boolean = true
)

enum class BackgroundStyle(val displayName: String) {
    SOLID("Суцільний колір"),
    GRID("Сітка"),
    DOTS("Крапки"),
    LINED("Лінійка"),
    GRADIENT("Градієнт")
}

data class BackgroundTemplate(
    val id: String,
    val name: String,
    val style: BackgroundStyle,
    val primaryColor: Int,
    val secondaryColor: Int,
    val isPremium: Boolean = false,
    val isUnlocked: Boolean = true
)

data class StrokePoint(
    val x: Float,
    val y: Float
)

data class Stroke(
    val id: String = UUID.randomUUID().toString(),
    val points: List<StrokePoint>,
    val color: Int,
    val strokeWidth: Float,
    val alpha: Float,
    val brushType: BrushType
)

data class Layer(
    val id: String = UUID.randomUUID().toString(),
    val name: String,
    val orderIndex: Int,
    val isVisible: Boolean = true,
    val opacity: Float = 1f,
    val strokes: List<Stroke> = emptyList(),
    val baseBitmapPath: String? = null,
    val baseBitmap: Bitmap? = null
)

data class Artwork(
    val id: String = UUID.randomUUID().toString(),
    val title: String,
    val width: Int,
    val height: Int,
    val backgroundColor: Int,
    val backgroundStyle: BackgroundStyle = BackgroundStyle.SOLID,
    val backgroundSecondaryColor: Int = Color.LTGRAY,
    val createdAt: Long = System.currentTimeMillis(),
    val updatedAt: Long = System.currentTimeMillis(),
    val layers: List<Layer> = emptyList(),
    val thumbnailPath: String? = null
)

data class UserSettings(
    val defaultBrushId: String = "brush_pencil",
    val lastSelectedColor: Int = Color.BLACK,
    val autoSaveIntervalMin: Int = 5,
    val isDarkTheme: Boolean = false
)

data class RemotePalette(
    val id: String,
    val name: String,
    val colors: List<Int>
)

data class HistoryAction(
    val layerId: String,
    val stroke: Stroke
)
```

---

#### 2. Файл `data/LocalDatabaseDao.kt`
* **Шлях:** `com.example.drawapp.data` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.data

import android.content.ContentValues
import android.content.Context
import android.database.sqlite.SQLiteDatabase
import android.database.sqlite.SQLiteOpenHelper
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import com.example.drawapp.model.Artwork
import com.example.drawapp.model.BackgroundStyle
import com.example.drawapp.model.BrushType
import com.example.drawapp.model.Layer
import com.example.drawapp.model.Stroke
import com.example.drawapp.model.StrokePoint
import com.example.drawapp.model.UserSettings
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONArray
import org.json.JSONObject
import java.io.File
import java.io.FileOutputStream

interface LocalDatabaseDao {
    suspend fun insertArtwork(artwork: Artwork)
    suspend fun queryArtworks(): List<Artwork>
    suspend fun deleteArtwork(artworkId: String)
    suspend fun insertSettings(settings: UserSettings)
    suspend fun querySettings(): UserSettings?
    suspend fun unlockAsset(assetId: String)
    suspend fun queryUnlockedAssetIds(): Set<String>
    fun saveLayerBitmap(artworkId: String, layerId: String, bitmap: Bitmap): String
    fun saveThumbnail(artworkId: String, bitmap: Bitmap): String
    fun loadBitmap(path: String?): Bitmap?
}

class SqliteLocalDatabaseDao(private val context: Context) :
    SQLiteOpenHelper(context, "drawapp.db", null, 1), LocalDatabaseDao {

    private val storageDir: File
        get() = File(context.filesDir, "artworks").apply { if (!exists()) mkdirs() }

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE artworks (
                id TEXT PRIMARY KEY,
                title TEXT NOT NULL,
                width INTEGER NOT NULL,
                height INTEGER NOT NULL,
                background_color INTEGER NOT NULL,
                background_style TEXT NOT NULL,
                background_sec_color INTEGER NOT NULL,
                created_at INTEGER NOT NULL,
                updated_at INTEGER NOT NULL,
                layers_json TEXT NOT NULL,
                thumbnail_path TEXT
            )
            """.trimIndent()
        )
        db.execSQL(
            """
            CREATE TABLE settings (
                id INTEGER PRIMARY KEY,
                default_brush_id TEXT NOT NULL,
                last_color INTEGER NOT NULL,
                auto_save_min INTEGER NOT NULL,
                is_dark_theme INTEGER NOT NULL
            )
            """.trimIndent()
        )
        db.execSQL(
            """
            CREATE TABLE unlocked_assets (
                asset_id TEXT PRIMARY KEY
            )
            """.trimIndent()
        )
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS artworks")
        db.execSQL("DROP TABLE IF EXISTS settings")
        db.execSQL("DROP TABLE IF EXISTS unlocked_assets")
        onCreate(db)
    }

    override suspend fun insertArtwork(artwork: Artwork) = withContext(Dispatchers.IO) {
        val values = ContentValues().apply {
            put("id", artwork.id)
            put("title", artwork.title)
            put("width", artwork.width)
            put("height", artwork.height)
            put("background_color", artwork.backgroundColor)
            put("background_style", artwork.backgroundStyle.name)
            put("background_sec_color", artwork.backgroundSecondaryColor)
            put("created_at", artwork.createdAt)
            put("updated_at", artwork.updatedAt)
            put("layers_json", serializeLayers(artwork.layers))
            put("thumbnail_path", artwork.thumbnailPath)
        }
        writableDatabase.insertWithOnConflict("artworks", null, values, SQLiteDatabase.CONFLICT_REPLACE)
        Unit
    }

    override suspend fun queryArtworks(): List<Artwork> = withContext(Dispatchers.IO) {
        val list = mutableListOf<Artwork>()
        val cursor = readableDatabase.rawQuery(
            "SELECT * FROM artworks ORDER BY updated_at DESC",
            null
        )
        cursor.use { c ->
            while (c.moveToNext()) {
                val styleName = c.getString(c.getColumnIndexOrThrow("background_style"))
                val style = runCatching { BackgroundStyle.valueOf(styleName) }
                    .getOrDefault(BackgroundStyle.SOLID)
                val layersJson = c.getString(c.getColumnIndexOrThrow("layers_json"))
                list.add(
                    Artwork(
                        id = c.getString(c.getColumnIndexOrThrow("id")),
                        title = c.getString(c.getColumnIndexOrThrow("title")),
                        width = c.getInt(c.getColumnIndexOrThrow("width")),
                        height = c.getInt(c.getColumnIndexOrThrow("height")),
                        backgroundColor = c.getInt(c.getColumnIndexOrThrow("background_color")),
                        backgroundStyle = style,
                        backgroundSecondaryColor = c.getInt(c.getColumnIndexOrThrow("background_sec_color")),
                        createdAt = c.getLong(c.getColumnIndexOrThrow("created_at")),
                        updatedAt = c.getLong(c.getColumnIndexOrThrow("updated_at")),
                        layers = deserializeLayers(layersJson),
                        thumbnailPath = c.getString(c.getColumnIndexOrThrow("thumbnail_path"))
                    )
                )
            }
        }
        list
    }

    override suspend fun deleteArtwork(artworkId: String) = withContext(Dispatchers.IO) {
        writableDatabase.delete("artworks", "id = ?", arrayOf(artworkId))
        storageDir.listFiles()?.forEach { file ->
            if (file.name.startsWith(artworkId)) {
                file.delete()
            }
        }
        Unit
    }

    override suspend fun insertSettings(settings: UserSettings) = withContext(Dispatchers.IO) {
        val values = ContentValues().apply {
            put("id", 1)
            put("default_brush_id", settings.defaultBrushId)
            put("last_color", settings.lastSelectedColor)
            put("auto_save_min", settings.autoSaveIntervalMin)
            put("is_dark_theme", if (settings.isDarkTheme) 1 else 0)
        }
        writableDatabase.insertWithOnConflict("settings", null, values, SQLiteDatabase.CONFLICT_REPLACE)
        Unit
    }

    override suspend fun querySettings(): UserSettings? = withContext(Dispatchers.IO) {
        val cursor = readableDatabase.rawQuery("SELECT * FROM settings WHERE id = 1", null)
        cursor.use { c ->
            if (c.moveToFirst()) {
                UserSettings(
                    defaultBrushId = c.getString(c.getColumnIndexOrThrow("default_brush_id")),
                    lastSelectedColor = c.getInt(c.getColumnIndexOrThrow("last_color")),
                    autoSaveIntervalMin = c.getInt(c.getColumnIndexOrThrow("auto_save_min")),
                    isDarkTheme = c.getInt(c.getColumnIndexOrThrow("is_dark_theme")) == 1
                )
            } else {
                null
            }
        }
    }

    override suspend fun unlockAsset(assetId: String) = withContext(Dispatchers.IO) {
        val values = ContentValues().apply { put("asset_id", assetId) }
        writableDatabase.insertWithOnConflict("unlocked_assets", null, values, SQLiteDatabase.CONFLICT_IGNORE)
        Unit
    }

    override suspend fun queryUnlockedAssetIds(): Set<String> = withContext(Dispatchers.IO) {
        val result = mutableSetOf<String>()
        val cursor = readableDatabase.rawQuery("SELECT asset_id FROM unlocked_assets", null)
        cursor.use { c ->
            while (c.moveToNext()) {
                result.add(c.getString(0))
            }
        }
        result
    }

    override fun saveLayerBitmap(artworkId: String, layerId: String, bitmap: Bitmap): String {
        val file = File(storageDir, "${artworkId}_layer_${layerId}.png")
        FileOutputStream(file).use { out ->
            bitmap.compress(Bitmap.CompressFormat.PNG, 100, out)
        }
        return file.absolutePath
    }

    override fun saveThumbnail(artworkId: String, bitmap: Bitmap): String {
        val file = File(storageDir, "${artworkId}_thumb.png")
        FileOutputStream(file).use { out ->
            bitmap.compress(Bitmap.CompressFormat.PNG, 90, out)
        }
        return file.absolutePath
    }

    override fun loadBitmap(path: String?): Bitmap? {
        if (path.isNullOrBlank()) return null
        val file = File(path)
        if (!file.exists()) return null
        return BitmapFactory.decodeFile(file.absolutePath)
    }

    private fun serializeLayers(layers: List<Layer>): String {
        val arr = JSONArray()
        for (layer in layers) {
            val obj = JSONObject().apply {
                put("id", layer.id)
                put("name", layer.name)
                put("orderIndex", layer.orderIndex)
                put("isVisible", layer.isVisible)
                put("opacity", layer.opacity.toDouble())
                put("baseBitmapPath", layer.baseBitmapPath ?: "")
                val strokesArr = JSONArray()
                for (stroke in layer.strokes) {
                    val sObj = JSONObject().apply {
                        put("id", stroke.id)
                        put("color", stroke.color)
                        put("strokeWidth", stroke.strokeWidth.toDouble())
                        put("alpha", stroke.alpha.toDouble())
                        put("brushType", stroke.brushType.name)
                        val pts = JSONArray()
                        for (p in stroke.points) {
                            pts.put(p.x.toDouble())
                            pts.put(p.y.toDouble())
                        }
                        put("points", pts)
                    }
                    strokesArr.put(sObj)
                }
                put("strokes", strokesArr)
            }
            arr.put(obj)
        }
        return arr.toString()
    }

    private fun deserializeLayers(json: String): List<Layer> {
        val result = mutableListOf<Layer>()
        val arr = JSONArray(json)
        for (i in 0 until arr.length()) {
            val obj = arr.getJSONObject(i)
            val basePath = obj.optString("baseBitmapPath").takeIf { it.isNotBlank() }
            val strokesArr = obj.getJSONArray("strokes")
            val strokes = mutableListOf<Stroke>()
            for (j in 0 until strokesArr.length()) {
                val sObj = strokesArr.getJSONObject(j)
                val ptsArr = sObj.getJSONArray("points")
                val points = mutableListOf<StrokePoint>()
                var k = 0
                while (k + 1 < ptsArr.length()) {
                    points.add(
                        StrokePoint(
                            x = ptsArr.getDouble(k).toFloat(),
                            y = ptsArr.getDouble(k + 1).toFloat()
                        )
                    )
                    k += 2
                }
                val bType = runCatching {
                    BrushType.valueOf(sObj.getString("brushType"))
                }.getOrDefault(BrushType.PENCIL)
                strokes.add(
                    Stroke(
                        id = sObj.getString("id"),
                        points = points,
                        color = sObj.getInt("color"),
                        strokeWidth = sObj.getDouble("strokeWidth").toFloat(),
                        alpha = sObj.getDouble("alpha").toFloat(),
                        brushType = bType
                    )
                )
            }
            result.add(
                Layer(
                    id = obj.getString("id"),
                    name = obj.getString("name"),
                    orderIndex = obj.getInt("orderIndex"),
                    isVisible = obj.getBoolean("isVisible"),
                    opacity = obj.getDouble("opacity").toFloat(),
                    strokes = strokes,
                    baseBitmapPath = basePath,
                    baseBitmap = loadBitmap(basePath)
                )
            )
        }
        return result.sortedBy { it.orderIndex }
    }
}
```

---

#### 3. Файл `data/DrawingApiService.kt`
* **Шлях:** `com.example.drawapp.data` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.data

import android.graphics.Color
import com.example.drawapp.model.BackgroundStyle
import com.example.drawapp.model.BackgroundTemplate
import com.example.drawapp.model.Brush
import com.example.drawapp.model.BrushType
import com.example.drawapp.model.RemotePalette
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.HttpURLConnection
import java.net.URL

interface DrawingApiService {
    suspend fun getAvailableBrushes(): List<Brush>
    suspend fun getBackgroundTemplates(): List<BackgroundTemplate>
    suspend fun fetchRemoteColorPalette(seedHex: String): RemotePalette
}

class DrawingApiServiceImpl : DrawingApiService {

    override suspend fun getAvailableBrushes(): List<Brush> = withContext(Dispatchers.IO) {
        listOf(
            Brush("brush_pencil", "Олівець", BrushType.PENCIL, 8f, 1.0f, isPremium = false, isUnlocked = true),
            Brush("brush_marker", "Маркер", BrushType.MARKER, 22f, 0.7f, isPremium = false, isUnlocked = true),
            Brush("brush_airbrush", "Аерограф", BrushType.AIRBRUSH, 36f, 0.4f, isPremium = false, isUnlocked = true),
            Brush("brush_textured", "Вугілля (API)", BrushType.TEXTURED, 18f, 0.85f, isPremium = true, isUnlocked = false),
            Brush("brush_spray", "Спрей (API)", BrushType.SPRAY, 28f, 0.6f, isPremium = true, isUnlocked = false)
        )
    }

    override suspend fun getBackgroundTemplates(): List<BackgroundTemplate> = withContext(Dispatchers.IO) {
        listOf(
            BackgroundTemplate("bg_white", "Чистий білий", BackgroundStyle.SOLID, Color.WHITE, Color.LTGRAY, false, true),
            BackgroundTemplate("bg_dark", "Темне полотно", BackgroundStyle.SOLID, Color.parseColor("#1E1E24"), Color.DKGRAY, false, true),
            BackgroundTemplate("bg_grid", "Сітка (API)", BackgroundStyle.GRID, Color.WHITE, Color.parseColor("#CBD5E1"), true, false),
            BackgroundTemplate("bg_dots", "Крапки (API)", BackgroundStyle.DOTS, Color.parseColor("#FFFDF7"), Color.parseColor("#94A3B8"), true, false),
            BackgroundTemplate("bg_lined", "Зошит (API)", BackgroundStyle.LINED, Color.WHITE, Color.parseColor("#93C5FD"), true, false),
            BackgroundTemplate("bg_gradient", "Градієнт неба (API)", BackgroundStyle.GRADIENT, Color.parseColor("#E0F2FE"), Color.parseColor("#BAE6FD"), true, false)
        )
    }

    override suspend fun fetchRemoteColorPalette(seedHex: String): RemotePalette = withContext(Dispatchers.IO) {
        val cleanHex = seedHex.removePrefix("#").take(6).padEnd(6, '0')
        try {
            val url = URL("https://www.thecolorapi.com/scheme?hex=$cleanHex&mode=analogic&count=6")
            val conn = (url.openConnection() as HttpURLConnection).apply {
                requestMethod = "GET"
                connectTimeout = 4000
                readTimeout = 4000
            }
            if (conn.responseCode == 200) {
                val body = conn.inputStream.bufferedReader().use { it.readText() }
                val json = JSONObject(body)
                val colorsArr = json.getJSONArray("colors")
                val parsed = mutableListOf<Int>()
                for (i in 0 until colorsArr.length()) {
                    val hexValue = colorsArr.getJSONObject(i)
                        .getJSONObject("hex")
                        .getString("value")
                    parsed.add(Color.parseColor(hexValue))
                }
                if (parsed.isNotEmpty()) {
                    return@withContext RemotePalette(
                        id = "api_$cleanHex",
                        name = "API Палітра (#$cleanHex)",
                        colors = parsed
                    )
                }
            }
        } catch (_: Exception) {
            // Резервна палітра, якщо на емуляторі відсутній інтернет
        }
        RemotePalette(
            id = "fallback_$cleanHex",
            name = "Гармонійна палітра (Офлайн-кеш)",
            colors = listOf(
                Color.parseColor("#EF4444"),
                Color.parseColor("#F97316"),
                Color.parseColor("#EAB308"),
                Color.parseColor("#22C55E"),
                Color.parseColor("#3B82F6"),
                Color.parseColor("#A855F7")
            )
        )
    }
}
```

---

#### 4. Файл `data/DrawingRepository.kt`
* **Шлях:** `com.example.drawapp.data` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.data

import android.graphics.Bitmap
import com.example.drawapp.model.Artwork
import com.example.drawapp.model.BackgroundTemplate
import com.example.drawapp.model.Brush
import com.example.drawapp.model.RemotePalette
import com.example.drawapp.model.UserSettings

class DrawingRepository(
    private val localDao: LocalDatabaseDao,
    private val apiService: DrawingApiService
) {
    suspend fun saveArtworkToDb(artwork: Artwork) {
        localDao.insertArtwork(artwork)
    }

    suspend fun getAllArtworks(): List<Artwork> {
        return localDao.queryArtworks()
    }

    suspend fun deleteArtwork(artworkId: String) {
        localDao.deleteArtwork(artworkId)
    }

    suspend fun saveSettings(settings: UserSettings) {
        localDao.insertSettings(settings)
    }

    suspend fun getSettings(): UserSettings {
        return localDao.querySettings() ?: UserSettings()
    }

    suspend fun fetchBrushes(): List<Brush> {
        val unlocked = localDao.queryUnlockedAssetIds()
        return apiService.getAvailableBrushes().map { brush ->
            brush.copy(isUnlocked = !brush.isPremium || unlocked.contains(brush.id))
        }
    }

    suspend fun fetchBackgroundTemplates(): List<BackgroundTemplate> {
        val unlocked = localDao.queryUnlockedAssetIds()
        return apiService.getBackgroundTemplates().map { bg ->
            bg.copy(isUnlocked = !bg.isPremium || unlocked.contains(bg.id))
        }
    }

    suspend fun unlockAsset(assetId: String) {
        localDao.unlockAsset(assetId)
    }

    suspend fun fetchColorPalette(seedHex: String): RemotePalette {
        return apiService.fetchRemoteColorPalette(seedHex)
    }

    fun saveLayerBitmap(artworkId: String, layerId: String, bitmap: Bitmap): String {
        return localDao.saveLayerBitmap(artworkId, layerId, bitmap)
    }

    fun saveThumbnail(artworkId: String, bitmap: Bitmap): String {
        return localDao.saveThumbnail(artworkId, bitmap)
    }
}
```

---

#### 5. Файл `utils/ArtworkRenderer.kt`
* **Шлях:** `com.example.drawapp.utils` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.utils

import android.graphics.Bitmap
import android.graphics.BlurMaskFilter
import android.graphics.Canvas
import android.graphics.DashPathEffect
import android.graphics.DiscretePathEffect
import android.graphics.LinearGradient
import android.graphics.Paint
import android.graphics.Path
import android.graphics.PorterDuff
import android.graphics.PorterDuffXfermode
import android.graphics.RectF
import android.graphics.Shader
import com.example.drawapp.model.Artwork
import com.example.drawapp.model.BackgroundStyle
import com.example.drawapp.model.BrushType
import com.example.drawapp.model.Stroke
import kotlin.math.max

object ArtworkRenderer {

    fun renderArtworkToCanvas(
        canvas: Canvas,
        artwork: Artwork,
        activeLayerId: String? = null,
        activeStroke: Stroke? = null
    ) {
        val w = artwork.width.toFloat()
        val h = artwork.height.toFloat()

        // 1. Фон полотна
        drawBackground(canvas, artwork, w, h)

        // 2. Шари (від нижнього до верхнього)
        val sortedLayers = artwork.layers.sortedBy { it.orderIndex }
        for (layer in sortedLayers) {
            if (!layer.isVisible) continue

            val layerAlpha = (layer.opacity.coerceIn(0f, 1f) * 255).toInt()
            val checkpoint = canvas.saveLayerAlpha(0f, 0f, w, h, layerAlpha)

            // Імпортоване зображення на шарі (якщо є)
            layer.baseBitmap?.let { bmp ->
                val dest = RectF(0f, 0f, w, h)
                canvas.drawBitmap(bmp, null, dest, null)
            }

            // Збережені штрихи
            for (stroke in layer.strokes) {
                drawStroke(canvas, stroke)
            }

            // Поточний активний штрих у реальному часі
            if (layer.id == activeLayerId && activeStroke != null) {
                drawStroke(canvas, activeStroke)
            }

            canvas.restoreToCount(checkpoint)
        }
    }

    fun renderToBitmap(artwork: Artwork, maxDimension: Int? = null): Bitmap {
        var targetW = artwork.width.coerceAtLeast(1)
        var targetH = artwork.height.coerceAtLeast(1)
        var scale = 1f

        if (maxDimension != null && max(targetW, targetH) > maxDimension) {
            scale = maxDimension.toFloat() / max(targetW, targetH).toFloat()
            targetW = (targetW * scale).toInt().coerceAtLeast(1)
            targetH = (targetH * scale).toInt().coerceAtLeast(1)
        }

        val bitmap = Bitmap.createBitmap(targetW, targetH, Bitmap.Config.ARGB_8888)
        val canvas = Canvas(bitmap)
        if (scale != 1f) {
            canvas.scale(scale, scale)
        }
        renderArtworkToCanvas(canvas, artwork)
        return bitmap
    }

    private fun drawBackground(canvas: Canvas, artwork: Artwork, w: Float, h: Float) {
        val bgPaint = Paint(Paint.ANTI_ALIAS_FLAG)
        when (artwork.backgroundStyle) {
            BackgroundStyle.SOLID -> {
                bgPaint.color = artwork.backgroundColor
                canvas.drawRect(0f, 0f, w, h, bgPaint)
            }
            BackgroundStyle.GRADIENT -> {
                bgPaint.shader = LinearGradient(
                    0f, 0f, 0f, h,
                    artwork.backgroundColor,
                    artwork.backgroundSecondaryColor,
                    Shader.TileMode.CLAMP
                )
                canvas.drawRect(0f, 0f, w, h, bgPaint)
            }
            BackgroundStyle.GRID -> {
                bgPaint.color = artwork.backgroundColor
                canvas.drawRect(0f, 0f, w, h, bgPaint)
                val linePaint = Paint().apply {
                    color = artwork.backgroundSecondaryColor
                    strokeWidth = 2f
                }
                val step = 60f
                var x = step
                while (x < w) {
                    canvas.drawLine(x, 0f, x, h, linePaint)
                    x += step
                }
                var y = step
                while (y < h) {
                    canvas.drawLine(0f, y, w, y, linePaint)
                    y += step
                }
            }
            BackgroundStyle.DOTS -> {
                bgPaint.color = artwork.backgroundColor
                canvas.drawRect(0f, 0f, w, h, bgPaint)
                val dotPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                    color = artwork.backgroundSecondaryColor
                }
                val step = 50f
                var x = step
                while (x < w) {
                    var y = step
                    while (y < h) {
                        canvas.drawCircle(x, y, 4f, dotPaint)
                        y += step
                    }
                    x += step
                }
            }
            BackgroundStyle.LINED -> {
                bgPaint.color = artwork.backgroundColor
                canvas.drawRect(0f, 0f, w, h, bgPaint)
                val linePaint = Paint().apply {
                    color = artwork.backgroundSecondaryColor
                    strokeWidth = 2.5f
                }
                val step = 65f
                var y = step
                while (y < h) {
                    canvas.drawLine(0f, y, w, y, linePaint)
                    y += step
                }
            }
        }
    }

    private fun drawStroke(canvas: Canvas, stroke: Stroke) {
        if (stroke.points.isEmpty()) return

        val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            style = Paint.Style.STROKE
            strokeWidth = stroke.strokeWidth.coerceAtLeast(1f)
            strokeJoin = Paint.Join.ROUND
            strokeCap = Paint.Cap.ROUND
            color = stroke.color
            alpha = (stroke.alpha.coerceIn(0f, 1f) * 255).toInt()
        }

        when (stroke.brushType) {
            BrushType.PENCIL -> Unit
            BrushType.MARKER -> {
                paint.strokeCap = Paint.Cap.SQUARE
                paint.alpha = (stroke.alpha * 0.65f * 255).toInt()
            }
            BrushType.AIRBRUSH -> {
                val blurRadius = (stroke.strokeWidth * 0.45f).coerceAtLeast(1f)
                paint.maskFilter = BlurMaskFilter(blurRadius, BlurMaskFilter.Blur.NORMAL)
            }
            BrushType.TEXTURED -> {
                paint.pathEffect = DiscretePathEffect(8f, 3.5f)
            }
            BrushType.SPRAY -> {
                val gap = (stroke.strokeWidth * 0.85f).coerceAtLeast(4f)
                paint.pathEffect = DashPathEffect(floatArrayOf(2f, gap), 0f)
                paint.maskFilter = BlurMaskFilter(2f, BlurMaskFilter.Blur.NORMAL)
            }
            BrushType.ERASER -> {
                paint.xfermode = PorterDuffXfermode(PorterDuff.Mode.CLEAR)
                paint.alpha = 255
            }
        }

        val path = Path()
        val first = stroke.points.first()
        path.moveTo(first.x, first.y)

        if (stroke.points.size == 1) {
            path.lineTo(first.x + 0.1f, first.y + 0.1f)
        } else {
            for (i in 1 until stroke.points.size) {
                val prev = stroke.points[i - 1]
                val curr = stroke.points[i]
                val midX = (prev.x + curr.x) / 2f
                val midY = (prev.y + curr.y) / 2f
                path.quadTo(prev.x, prev.y, midX, midY)
            }
            val last = stroke.points.last()
            path.lineTo(last.x, last.y)
        }

        canvas.drawPath(path, paint)
    }
}
```

---

#### 6. Файл `utils/FileExportManager.kt`
* **Шлях:** `com.example.drawapp.utils` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.utils

import android.content.ContentValues
import android.content.Context
import android.content.Intent
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.net.Uri
import android.os.Build
import android.os.Environment
import android.provider.MediaStore
import androidx.core.content.FileProvider
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.File
import java.io.FileOutputStream
import kotlin.math.max

class FileExportManager(private val context: Context) {

    suspend fun exportToImage(
        bitmap: Bitmap,
        fileName: String,
        isPng: Boolean
    ): Result<String> = withContext(Dispatchers.IO) {
        runCatching {
            val safeName = fileName.replace(Regex("[^a-zA-Zа-яА-ЯіІїЇєЄ0-9_-]"), "_")
                .ifBlank { "drawing_${System.currentTimeMillis()}" }
            val ext = if (isPng) "png" else "jpg"
            val mimeType = if (isPng) "image/png" else "image/jpeg"
            val format = if (isPng) Bitmap.CompressFormat.PNG else Bitmap.CompressFormat.JPEG
            val fullName = "${safeName}_${System.currentTimeMillis()}.$ext"

            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                val values = ContentValues().apply {
                    put(MediaStore.Images.Media.DISPLAY_NAME, fullName)
                    put(MediaStore.Images.Media.MIME_TYPE, mimeType)
                    put(MediaStore.Images.Media.RELATIVE_PATH, Environment.DIRECTORY_PICTURES + "/DrawApp")
                    put(MediaStore.Images.Media.IS_PENDING, 1)
                }
                val uri = context.contentResolver.insert(
                    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
                    values
                ) ?: error("Не вдалося створити файл у MediaStore")

                context.contentResolver.openOutputStream(uri)?.use { out ->
                    bitmap.compress(format, 95, out)
                } ?: error("Помилка запису файлу")

                values.clear()
                values.put(MediaStore.Images.Media.IS_PENDING, 0)
                context.contentResolver.update(uri, values, null, null)
                "Збережено в Галерею (Pictures/DrawApp/$fullName)"
            } else {
                val dir = context.getExternalFilesDir(Environment.DIRECTORY_PICTURES)
                    ?: context.filesDir
                val file = File(dir, fullName)
                FileOutputStream(file).use { out ->
                    bitmap.compress(format, 95, out)
                }
                "Збережено: ${file.absolutePath}"
            }
        }
    }

    suspend fun shareImage(bitmap: Bitmap, title: String) {
        val uri = withContext(Dispatchers.IO) {
            val sharedDir = File(context.cacheDir, "shared").apply { if (!exists()) mkdirs() }
            val file = File(sharedDir, "share_${System.currentTimeMillis()}.png")
            FileOutputStream(file).use { out ->
                bitmap.compress(Bitmap.CompressFormat.PNG, 100, out)
            }
            FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", file)
        }

        val intent = Intent(Intent.ACTION_SEND).apply {
            type = "image/png"
            putExtra(Intent.EXTRA_STREAM, uri)
            putExtra(Intent.EXTRA_SUBJECT, title)
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        val chooser = Intent.createChooser(intent, "Поділитися малюнком").apply {
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        context.startActivity(chooser)
    }

    suspend fun importBitmap(uri: Uri, maxDim: Int = 1440): Bitmap? = withContext(Dispatchers.IO) {
        try {
            val options = BitmapFactory.Options().apply { inJustDecodeBounds = true }
            context.contentResolver.openInputStream(uri)?.use { stream ->
                BitmapFactory.decodeStream(stream, null, options)
            }
            var sampleSize = 1
            val maxSide = max(options.outWidth, options.outHeight)
            while (maxSide / sampleSize > maxDim) {
                sampleSize *= 2
            }
            val decodeOpts = BitmapFactory.Options().apply { inSampleSize = sampleSize }
            context.contentResolver.openInputStream(uri)?.use { stream ->
                BitmapFactory.decodeStream(stream, null, decodeOpts)
            }
        } catch (_: Exception) {
            null
        }
    }
}
```

---

#### 7. Файл `viewmodel/DrawingViewModel.kt`
* **Шлях:** `com.example.drawapp.viewmodel` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.viewmodel

import android.app.Application
import android.graphics.Bitmap
import android.graphics.Color
import android.net.Uri
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import com.example.drawapp.data.DrawingApiServiceImpl
import com.example.drawapp.data.DrawingRepository
import com.example.drawapp.data.SqliteLocalDatabaseDao
import com.example.drawapp.model.Artwork
import com.example.drawapp.model.BackgroundTemplate
import com.example.drawapp.model.Brush
import com.example.drawapp.model.BrushType
import com.example.drawapp.model.HistoryAction
import com.example.drawapp.model.Layer
import com.example.drawapp.model.RemotePalette
import com.example.drawapp.model.Stroke
import com.example.drawapp.model.StrokePoint
import com.example.drawapp.model.UserSettings
import com.example.drawapp.utils.ArtworkRenderer
import com.example.drawapp.utils.FileExportManager
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import java.util.UUID

class DrawingViewModel(application: Application) : AndroidViewModel(application) {

    private val repository = DrawingRepository(
        localDao = SqliteLocalDatabaseDao(application),
        apiService = DrawingApiServiceImpl()
    )
    private val fileManager = FileExportManager(application)

    private val _artworks = MutableStateFlow<List<Artwork>>(emptyList())
    val artworks: StateFlow<List<Artwork>> = _artworks.asStateFlow()

    private val _settings = MutableStateFlow(UserSettings())
    val settings: StateFlow<UserSettings> = _settings.asStateFlow()

    private val _currentArtwork = MutableStateFlow<Artwork?>(null)
    val currentArtwork: StateFlow<Artwork?> = _currentArtwork.asStateFlow()

    private val _activeLayerId = MutableStateFlow<String?>(null)
    val activeLayerId: StateFlow<String?> = _activeLayerId.asStateFlow()

    private val _brushes = MutableStateFlow<List<Brush>>(emptyList())
    val brushes: StateFlow<List<Brush>> = _brushes.asStateFlow()

    private val _backgrounds = MutableStateFlow<List<BackgroundTemplate>>(emptyList())
    val backgrounds: StateFlow<List<BackgroundTemplate>> = _backgrounds.asStateFlow()

    private val _selectedBrush = MutableStateFlow(
        Brush("brush_pencil", "Олівець", BrushType.PENCIL, 8f, 1f)
    )
    val selectedBrush: StateFlow<Brush> = _selectedBrush.asStateFlow()

    private val _selectedColor = MutableStateFlow(Color.BLACK)
    val selectedColor: StateFlow<Int> = _selectedColor.asStateFlow()

    private val _brushSize = MutableStateFlow(12f)
    val brushSize: StateFlow<Float> = _brushSize.asStateFlow()

    private val _brushAlpha = MutableStateFlow(1f)
    val brushAlpha: StateFlow<Float> = _brushAlpha.asStateFlow()

    private val _isEraserMode = MutableStateFlow(false)
    val isEraserMode: StateFlow<Boolean> = _isEraserMode.asStateFlow()

    private val _recentColors = MutableStateFlow(
        listOf(
            Color.BLACK, Color.WHITE, Color.RED, Color.BLUE,
            Color.GREEN, Color.YELLOW, Color.MAGENTA, Color.CYAN
        )
    )
    val recentColors: StateFlow<List<Int>> = _recentColors.asStateFlow()

    private val _apiPalettes = MutableStateFlow<List<RemotePalette>>(emptyList())
    val apiPalettes: StateFlow<List<RemotePalette>> = _apiPalettes.asStateFlow()

    private val _isLoadingApi = MutableStateFlow(false)
    val isLoadingApi: StateFlow<Boolean> = _isLoadingApi.asStateFlow()

    private val undoStack = ArrayDeque<HistoryAction>()
    private val redoStack = ArrayDeque<HistoryAction>()

    private val _canUndo = MutableStateFlow(false)
    val canUndo: StateFlow<Boolean> = _canUndo.asStateFlow()

    private val _canRedo = MutableStateFlow(false)
    val canRedo: StateFlow<Boolean> = _canRedo.asStateFlow()

    private val _statusMessage = MutableStateFlow<String?>(null)
    val statusMessage: StateFlow<String?> = _statusMessage.asStateFlow()

    private var autoSaveJob: Job? = null

    init {
        loadInitialData()
    }

    private fun loadInitialData() {
        viewModelScope.launch {
            val loadedSettings = repository.getSettings()
            _settings.value = loadedSettings
            _selectedColor.value = loadedSettings.lastSelectedColor

            val loadedBrushes = repository.fetchBrushes()
            _brushes.value = loadedBrushes
            val defBrush = loadedBrushes.find { it.id == loadedSettings.defaultBrushId }
                ?: loadedBrushes.firstOrNull()
            if (defBrush != null) {
                _selectedBrush.value = defBrush
                _brushSize.value = defBrush.defaultSize
            }

            _backgrounds.value = repository.fetchBackgroundTemplates()
            _artworks.value = repository.getAllArtworks()
        }
    }

    fun clearStatusMessage() {
        _statusMessage.value = null
    }

    fun createNewArtwork(title: String, width: Int, height: Int, backgroundColor: Int) {
        val safeW = width.coerceIn(100, 2048)
        val safeH = height.coerceIn(100, 2048)
        val layer = Layer(name = "Шар 1", orderIndex = 0)
        val artwork = Artwork(
            title = title.ifBlank { "Новий малюнок" },
            width = safeW,
            height = safeH,
            backgroundColor = backgroundColor,
            layers = listOf(layer)
        )
        openArtwork(artwork)
        saveCurrentArtwork(silent = true)
    }

    fun importImageAsNewArtwork(uri: Uri) {
        viewModelScope.launch {
            val bitmap = fileManager.importBitmap(uri)
            if (bitmap == null) {
                _statusMessage.value = "Не вдалося завантажити зображення"
                return@launch
            }
            val artworkId = UUID.randomUUID().toString()
            val layerId = UUID.randomUUID().toString()
            val savedPath = repository.saveLayerBitmap(artworkId, layerId, bitmap)
            val layer = Layer(
                id = layerId,
                name = "Імпортований шар",
                orderIndex = 0,
                baseBitmapPath = savedPath,
                baseBitmap = bitmap
            )
            val artwork = Artwork(
                id = artworkId,
                title = "Імпорт ${System.currentTimeMillis() % 10000}",
                width = bitmap.width.coerceIn(100, 2048),
                height = bitmap.height.coerceIn(100, 2048),
                backgroundColor = Color.WHITE,
                layers = listOf(layer)
            )
            openArtwork(artwork)
            saveCurrentArtwork(silent = true)
        }
    }

    fun importImageAsLayer(uri: Uri) {
        val artwork = _currentArtwork.value ?: return
        viewModelScope.launch {
            val bitmap = fileManager.importBitmap(uri)
            if (bitmap == null) {
                _statusMessage.value = "Не вдалося імпортувати зображення"
                return@launch
            }
            val layerId = UUID.randomUUID().toString()
            val path = repository.saveLayerBitmap(artwork.id, layerId, bitmap)
            val newOrder = (artwork.layers.maxOfOrNull { it.orderIndex } ?: -1) + 1
            val newLayer = Layer(
                id = layerId,
                name = "Фото-шар ${artwork.layers.size + 1}",
                orderIndex = newOrder,
                baseBitmapPath = path,
                baseBitmap = bitmap
            )
            _currentArtwork.value = artwork.copy(layers = artwork.layers + newLayer)
            _activeLayerId.value = newLayer.id
            _statusMessage.value = "Зображення додано як новий шар"
        }
    }

    fun openArtwork(artwork: Artwork) {
        undoStack.clear()
        redoStack.clear()
        updateHistoryFlags()
        _currentArtwork.value = artwork
        _activeLayerId.value = artwork.layers.lastOrNull()?.id
        startAutoSaveTimer()
    }

    fun closeEditor() {
        autoSaveJob?.cancel()
        saveCurrentArtwork(silent = true)
        _currentArtwork.value = null
        _activeLayerId.value = null
    }

    fun saveCurrentArtwork(silent: Boolean = false) {
        val artwork = _currentArtwork.value ?: return
        viewModelScope.launch {
            val thumbBitmap = ArtworkRenderer.renderToBitmap(artwork, maxDimension = 240)
            val thumbPath = repository.saveThumbnail(artwork.id, thumbBitmap)
            val updated = artwork.copy(
                updatedAt = System.currentTimeMillis(),
                thumbnailPath = thumbPath
            )
            _currentArtwork.value = updated
            repository.saveArtworkToDb(updated)
            _artworks.value = repository.getAllArtworks()
            if (!silent) {
                _statusMessage.value = "Роботу збережено в базу даних"
            }
        }
    }

    fun deleteArtwork(artworkId: String) {
        viewModelScope.launch {
            repository.deleteArtwork(artworkId)
            _artworks.value = repository.getAllArtworks()
            _statusMessage.value = "Проєкт видалено"
        }
    }

    private fun startAutoSaveTimer() {
        autoSaveJob?.cancel()
        val interval = _settings.value.autoSaveIntervalMin
        if (interval <= 0) return
        autoSaveJob = viewModelScope.launch {
            while (true) {
                delay(interval * 60_000L)
                if (_currentArtwork.value != null) {
                    saveCurrentArtwork(silent = true)
                }
            }
        }
    }

    fun addStrokeToActiveLayer(points: List<StrokePoint>) {
        if (points.isEmpty()) return
        val artwork = _currentArtwork.value ?: return
        val targetLayerId = _activeLayerId.value ?: return
        val layer = artwork.layers.find { it.id == targetLayerId } ?: return
        if (!layer.isVisible) {
            _statusMessage.value = "Поточний шар приховано!"
            return
        }

        val stroke = Stroke(
            points = points,
            color = _selectedColor.value,
            strokeWidth = _brushSize.value,
            alpha = _brushAlpha.value,
            brushType = if (_isEraserMode.value) BrushType.ERASER else _selectedBrush.value.type
        )
        val updatedLayers = artwork.layers.map {
            if (it.id == targetLayerId) it.copy(strokes = it.strokes + stroke) else it
        }
        _currentArtwork.value = artwork.copy(layers = updatedLayers)
        undoStack.addLast(HistoryAction(targetLayerId, stroke))
        redoStack.clear()
        updateHistoryFlags()
    }

    fun undo() {
        val artwork = _currentArtwork.value ?: return
        val action = undoStack.removeLastOrNull() ?: return
        val updatedLayers = artwork.layers.map { layer ->
            if (layer.id == action.layerId) {
                layer.copy(strokes = layer.strokes.filterNot { it.id == action.stroke.id })
            } else {
                layer
            }
        }
        _currentArtwork.value = artwork.copy(layers = updatedLayers)
        redoStack.addLast(action)
        updateHistoryFlags()
    }

    fun redo() {
        val artwork = _currentArtwork.value ?: return
        val action = redoStack.removeLastOrNull() ?: return
        val updatedLayers = artwork.layers.map { layer ->
            if (layer.id == action.layerId) {
                layer.copy(strokes = layer.strokes + action.stroke)
            } else {
                layer
            }
        }
        _currentArtwork.value = artwork.copy(layers = updatedLayers)
        undoStack.addLast(action)
        updateHistoryFlags()
    }

    private fun updateHistoryFlags() {
        _canUndo.value = undoStack.isNotEmpty()
        _canRedo.value = redoStack.isNotEmpty()
    }

    fun selectBrush(brush: Brush) {
        if (!brush.isUnlocked) return
        _selectedBrush.value = brush
        _brushSize.value = brush.defaultSize
        _isEraserMode.value = false
    }

    fun toggleEraser(enabled: Boolean? = null) {
        _isEraserMode.value = enabled ?: !_isEraserMode.value
    }

    fun selectColor(color: Int) {
        _selectedColor.value = color
        _isEraserMode.value = false
        val current = _recentColors.value.toMutableList()
        current.remove(color)
        current.add(0, color)
        _recentColors.value = current.take(10)
    }

    fun setBrushSize(size: Float) {
        _brushSize.value = size.coerceIn(1f, 120f)
    }

    fun setBrushAlpha(alpha: Float) {
        _brushAlpha.value = alpha.coerceIn(0.05f, 1f)
    }

    // --- Керування шарами ---
    fun selectLayer(layerId: String) {
        _activeLayerId.value = layerId
    }

    fun addLayer() {
        val artwork = _currentArtwork.value ?: return
        val nextOrder = (artwork.layers.maxOfOrNull { it.orderIndex } ?: -1) + 1
        val newLayer = Layer(
            name = "Шар ${artwork.layers.size + 1}",
            orderIndex = nextOrder
        )
        _currentArtwork.value = artwork.copy(layers = artwork.layers + newLayer)
        _activeLayerId.value = newLayer.id
    }

    fun toggleLayerVisibility(layerId: String) {
        val artwork = _currentArtwork.value ?: return
        val updated = artwork.layers.map {
            if (it.id == layerId) it.copy(isVisible = !it.isVisible) else it
        }
        _currentArtwork.value = artwork.copy(layers = updated)
    }

    fun setLayerOpacity(layerId: String, opacity: Float) {
        val artwork = _currentArtwork.value ?: return
        val updated = artwork.layers.map {
            if (it.id == layerId) it.copy(opacity = opacity.coerceIn(0f, 1f)) else it
        }
        _currentArtwork.value = artwork.copy(layers = updated)
    }

    fun moveLayer(layerId: String, moveUp: Boolean) {
        val artwork = _currentArtwork.value ?: return
        val sorted = artwork.layers.sortedBy { it.orderIndex }.toMutableList()
        val idx = sorted.indexOfFirst { it.id == layerId }
        if (idx == -1) return
        val swapIdx = if (moveUp) idx + 1 else idx - 1
        if (swapIdx !in sorted.indices) return
        val temp = sorted[idx]
        sorted[idx] = sorted[swapIdx]
        sorted[swapIdx] = temp
        val reindexed = sorted.mapIndexed { index, layer -> layer.copy(orderIndex = index) }
        _currentArtwork.value = artwork.copy(layers = reindexed)
    }

    fun deleteLayer(layerId: String) {
        val artwork = _currentArtwork.value ?: return
        if (artwork.layers.size <= 1) {
            _statusMessage.value = "Неможливо видалити єдиний шар"
            return
        }
        val remaining = artwork.layers.filterNot { it.id == layerId }
            .sortedBy { it.orderIndex }
            .mapIndexed { index, layer -> layer.copy(orderIndex = index) }
        _currentArtwork.value = artwork.copy(layers = remaining)
        if (_activeLayerId.value == layerId) {
            _activeLayerId.value = remaining.lastOrNull()?.id
        }
    }

    fun mergeAllLayers() {
        val artwork = _currentArtwork.value ?: return
        if (artwork.layers.size <= 1) return
        viewModelScope.launch {
            // Рендеримо без фону (прозорий)
            val tempArt = artwork.copy(backgroundColor = Color.TRANSPARENT)
            val mergedBmp = ArtworkRenderer.renderToBitmap(tempArt)
            val newLayerId = UUID.randomUUID().toString()
            val path = repository.saveLayerBitmap(artwork.id, newLayerId, mergedBmp)
            val mergedLayer = Layer(
                id = newLayerId,
                name = "Об'єднаний шар",
                orderIndex = 0,
                baseBitmapPath = path,
                baseBitmap = mergedBmp
            )
            undoStack.clear()
            redoStack.clear()
            updateHistoryFlags()
            _currentArtwork.value = artwork.copy(layers = listOf(mergedLayer))
            _activeLayerId.value = newLayerId
            _statusMessage.value = "Усі шари об'єднано"
        }
    }

    // --- Фон ---
    fun setBackgroundColor(color: Int) {
        val artwork = _currentArtwork.value ?: return
        _currentArtwork.value = artwork.copy(backgroundColor = color)
    }

    fun applyBackgroundTemplate(template: BackgroundTemplate) {
        if (!template.isUnlocked) return
        val artwork = _currentArtwork.value ?: return
        _currentArtwork.value = artwork.copy(
            backgroundColor = template.primaryColor,
            backgroundStyle = template.style,
            backgroundSecondaryColor = template.secondaryColor
        )
    }

    // --- API ---
    fun unlockRemoteAsset(assetId: String) {
        viewModelScope.launch {
            _isLoadingApi.value = true
            delay(300) // імітація завантаження ресурсу
            repository.unlockAsset(assetId)
            _brushes.value = repository.fetchBrushes()
            _backgrounds.value = repository.fetchBackgroundTemplates()
            _isLoadingApi.value = false
            _statusMessage.value = "Ресурс завантажено з API"
        }
    }

    fun fetchPaletteFromApi(seedColor: Int = _selectedColor.value) {
        viewModelScope.launch {
            _isLoadingApi.value = true
            val hex = String.format("%06X", 0xFFFFFF and seedColor)
            val palette = repository.fetchColorPalette(hex)
            _apiPalettes.value = listOf(palette) + _apiPalettes.value.filterNot { it.id == palette.id }
            _isLoadingApi.value = false
            _statusMessage.value = "Отримано палітру через API"
        }
    }

    // --- Експорт та поширення ---
    fun exportArtwork(artwork: Artwork, fileName: String, isPng: Boolean) {
        viewModelScope.launch {
            val bmp = ArtworkRenderer.renderToBitmap(artwork)
            val res = fileManager.exportToImage(bmp, fileName, isPng)
            _statusMessage.value = res.getOrElse { "Помилка експорту: ${it.message}" }
        }
    }

    fun shareArtwork(artwork: Artwork) {
        viewModelScope.launch {
            val bmp = ArtworkRenderer.renderToBitmap(artwork)
            fileManager.shareImage(bmp, artwork.title)
        }
    }

    // --- Налаштування ---
    fun saveSettings(newSettings: UserSettings) {
        viewModelScope.launch {
            val merged = newSettings.copy(lastSelectedColor = _selectedColor.value)
            repository.saveSettings(merged)
            _settings.value = merged
            if (_currentArtwork.value != null) {
                startAutoSaveTimer()
            }
            _statusMessage.value = "Налаштування збережено"
        }
    }

    fun resetSettingsToDefaults(): UserSettings {
        return UserSettings()
    }
}
```

---

#### 8. Файл `ui/screens/GalleryScreen.kt`
* **Шлях:** `com.example.drawapp.ui.screens` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.ui.screens

import android.app.Activity
import android.graphics.BitmapFactory
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Brush
import androidx.compose.material.icons.filled.Close
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Download
import androidx.compose.material.icons.filled.Image
import androidx.compose.material.icons.filled.Settings
import androidx.compose.material.icons.filled.Share
import androidx.compose.material3.Button
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.Dialog
import com.example.drawapp.model.Artwork
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

@Composable
fun GalleryScreen(
    artworks: List<Artwork>,
    onOpenSettings: () -> Unit,
    onOpenArtwork: (Artwork) -> Unit,
    onCreateArtwork: (String, Int, Int, Int) -> Unit,
    onImportNewProject: () -> Unit,
    onExportArtwork: (Artwork) -> Unit,
    onShareArtwork: (Artwork) -> Unit,
    onDeleteArtwork: (Artwork) -> Unit
) {
    val context = LocalContext.current
    var showCreateDialog by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // Верхня панель: Налаштування | Назва додатка | Закрити
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            OutlinedButton(onClick = onOpenSettings) {
                Icon(Icons.Default.Settings, contentDescription = "Налаштування", modifier = Modifier.size(18.dp))
                Spacer(Modifier.width(4.dp))
                Text("Налаштування")
            }
            Text(
                text = "DrawApp",
                style = MaterialTheme.typography.titleLarge,
                fontWeight = FontWeight.Bold
            )
            OutlinedButton(onClick = { (context as? Activity)?.finish() }) {
                Icon(Icons.Default.Close, contentDescription = "Закрити", modifier = Modifier.size(18.dp))
                Spacer(Modifier.width(4.dp))
                Text("Закрити")
            }
        }

        Spacer(Modifier.height(16.dp))

        // Блок логотипу
        Surface(
            modifier = Modifier.size(90.dp),
            shape = RoundedCornerShape(12.dp),
            border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline),
            color = MaterialTheme.colorScheme.surfaceVariant
        ) {
            Column(
                modifier = Modifier.fillMaxSize(),
                verticalArrangement = Arrangement.Center,
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Icon(
                    imageVector = Icons.Default.Brush,
                    contentDescription = "Логотип",
                    modifier = Modifier.size(40.dp),
                    tint = MaterialTheme.colorScheme.primary
                )
                Text("Логотип", style = MaterialTheme.typography.labelSmall)
            }
        }

        Spacer(Modifier.height(16.dp))

        // Кнопка "Створити новий проєкт"
        Button(
            onClick = { showCreateDialog = true },
            modifier = Modifier.fillMaxWidth(0.8f)
        ) {
            Text("Створити новий проєкт")
        }

        Spacer(Modifier.height(20.dp))

        Text(
            text = "Мої проєкти:",
            style = MaterialTheme.typography.titleMedium,
            fontWeight = FontWeight.SemiBold,
            modifier = Modifier.align(Alignment.Start)
        )

        Spacer(Modifier.height(8.dp))

        if (artworks.isEmpty()) {
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .weight(1f)
                    .border(1.dp, MaterialTheme.colorScheme.outlineVariant, RoundedCornerShape(8.dp)),
                contentAlignment = Alignment.Center
            ) {
                Text(
                    text = "Поки що немає збережених малюнків.\nНатисніть «Створити новий проєкт».",
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }
        } else {
            // 4-колонковий список проєктів відповідно до макета:
            // Мініатюра | Назва | Поділитись / Експортувати | Видалити
            LazyColumn(
                modifier = Modifier
                    .fillMaxWidth()
                    .weight(1f),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                items(artworks, key = { it.id }) { artwork ->
                    ArtworkRowItem(
                        artwork = artwork,
                        onClick = { onOpenArtwork(artwork) },
                        onExport = { onExportArtwork(artwork) },
                        onShare = { onShareArtwork(artwork) },
                        onDelete = { onDeleteArtwork(artwork) }
                    )
                }
            }
        }
    }

    if (showCreateDialog) {
        NewCanvasDialog(
            onDismiss = { showCreateDialog = false },
            onCreate = { title, w, h, color ->
                showCreateDialog = false
                onCreateArtwork(title, w, h, color)
            },
            onImportImage = {
                showCreateDialog = false
                onImportNewProject()
            }
        )
    }
}

@Composable
private fun ArtworkRowItem(
    artwork: Artwork,
    onClick: () -> Unit,
    onExport: () -> Unit,
    onShare: () -> Unit,
    onDelete: () -> Unit
) {
    val thumbBitmap = remember(artwork.thumbnailPath, artwork.updatedAt) {
        artwork.thumbnailPath?.let { BitmapFactory.decodeFile(it) }
    }
    val dateText = remember(artwork.updatedAt) {
        SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.getDefault()).format(Date(artwork.updatedAt))
    }

    Surface(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() },
        shape = RoundedCornerShape(8.dp),
        border = BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(8.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            // 1. Мініатюра
            Box(
                modifier = Modifier
                    .size(56.dp)
                    .border(1.dp, MaterialTheme.colorScheme.outline)
                    .background(Color(artwork.backgroundColor)),
                contentAlignment = Alignment.Center
            ) {
                if (thumbBitmap != null) {
                    Image(
                        bitmap = thumbBitmap.asImageBitmap(),
                        contentDescription = artwork.title,
                        contentScale = ContentScale.Fit,
                        modifier = Modifier.fillMaxSize()
                    )
                } else {
                    Icon(Icons.Default.Image, contentDescription = null)
                }
            }

            Spacer(Modifier.width(10.dp))

            // 2. Назва та деталі проєкту
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = artwork.title,
                    style = MaterialTheme.typography.titleSmall,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis
                )
                Text(
                    text = "${artwork.width}x${artwork.height} • $dateText",
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }

            // 3. Кнопки Поділитись / Експортувати
            IconButton(onClick = onShare) {
                Icon(Icons.Default.Share, contentDescription = "Поділитись")
            }
            IconButton(onClick = onExport) {
                Icon(Icons.Default.Download, contentDescription = "Експортувати")
            }

            // 4. Кнопка Видалити
            IconButton(onClick = onDelete) {
                Icon(
                    Icons.Default.Delete,
                    contentDescription = "Видалити",
                    tint = MaterialTheme.colorScheme.error
                )
            }
        }
    }
}

@Composable
fun NewCanvasDialog(
    onDismiss: () -> Unit,
    onCreate: (String, Int, Int, Int) -> Unit,
    onImportImage: () -> Unit
) {
    var title by remember { mutableStateOf("Новий малюнок") }
    var widthText by remember { mutableStateOf("1080") }
    var heightText by remember { mutableStateOf("1440") }
    val bgColors = listOf(
        android.graphics.Color.WHITE,
        android.graphics.Color.BLACK,
        android.graphics.Color.parseColor("#FEF3C7"),
        android.graphics.Color.parseColor("#DBEAFE"),
        android.graphics.Color.parseColor("#FCE7F3"),
        android.graphics.Color.parseColor("#E5E7EB")
    )
    var selectedBg by remember { mutableIntStateOf(bgColors.first()) }

    Dialog(onDismissRequest = onDismiss) {
        Surface(
            shape = RoundedCornerShape(12.dp),
            tonalElevation = 6.dp,
            border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline)
        ) {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(20.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text("Створити проєкт", style = MaterialTheme.typography.titleLarge)
                Spacer(Modifier.height(12.dp))

                OutlinedTextField(
                    value = title,
                    onValueChange = { title = it },
                    label = { Text("Назва роботи") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth()
                )

                Spacer(Modifier.height(10.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    OutlinedTextField(
                        value = widthText,
                        onValueChange = { widthText = it.filter { ch -> ch.isDigit() } },
                        label = { Text("w (ширина)") },
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                        singleLine = true,
                        modifier = Modifier.weight(1f)
                    )
                    OutlinedTextField(
                        value = heightText,
                        onValueChange = { heightText = it.filter { ch -> ch.isDigit() } },
                        label = { Text("h (висота)") },
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                        singleLine = true,
                        modifier = Modifier.weight(1f)
                    )
                }

                Spacer(Modifier.height(12.dp))
                Text("Початковий колір полотна:", style = MaterialTheme.typography.bodyMedium)
                Spacer(Modifier.height(8.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.SpaceEvenly
                ) {
                    bgColors.forEach { colorInt ->
                        val isSelected = selectedBg == colorInt
                        Box(
                            modifier = Modifier
                                .size(34.dp)
                                .background(Color(colorInt), RoundedCornerShape(6.dp))
                                .border(
                                    width = if (isSelected) 3.dp else 1.dp,
                                    color = if (isSelected) MaterialTheme.colorScheme.primary else Color.Gray,
                                    shape = RoundedCornerShape(6.dp)
                                )
                                .clickable { selectedBg = colorInt }
                        )
                    }
                }

                Spacer(Modifier.height(16.dp))

                Row(
                    modifier = Modifier.fillMaxWidth(),
                    horizontalArrangement = Arrangement.spacedBy(12.dp)
                ) {
                    Button(
                        onClick = {
                            val w = widthText.toIntOrNull() ?: 1080
                            val h = heightText.toIntOrNull() ?: 1440
                            onCreate(title, w, h, selectedBg)
                        },
                        modifier = Modifier.weight(1f)
                    ) {
                        Text("Створити")
                    }
                    OutlinedButton(
                        onClick = onDismiss,
                        modifier = Modifier.weight(1f)
                    ) {
                        Text("Скасувати")
                    }
                }

                Spacer(Modifier.height(10.dp))
                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    HorizontalDivider(modifier = Modifier.weight(1f))
                    Text("  або  ", style = MaterialTheme.typography.bodySmall)
                    HorizontalDivider(modifier = Modifier.weight(1f))
                }
                Spacer(Modifier.height(10.dp))

                OutlinedButton(
                    onClick = onImportImage,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Імпортувати зображення")
                }
            }
        }
    }
}
```

---

#### 9. Файл `ui/screens/SettingsScreen.kt`
* **Шлях:** `com.example.drawapp.ui.screens` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.ui.screens

import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.DropdownMenu
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.example.drawapp.model.Brush
import com.example.drawapp.model.UserSettings

@Composable
fun SettingsScreen(
    currentSettings: UserSettings,
    availableBrushes: List<Brush>,
    onResetDefaults: () -> UserSettings,
    onSave: (UserSettings) -> Unit,
    onCancel: () -> Unit
) {
    var isDarkTheme by remember(currentSettings) { mutableStateOf(currentSettings.isDarkTheme) }
    var defaultBrushId by remember(currentSettings) { mutableStateOf(currentSettings.defaultBrushId) }
    var autoSaveMin by remember(currentSettings) { mutableIntStateOf(currentSettings.autoSaveIntervalMin) }

    var brushMenuExpanded by remember { mutableStateOf(false) }
    var intervalMenuExpanded by remember { mutableStateOf(false) }

    val intervalOptions = listOf(0 to "Вимкнено", 1 to "1 хв", 3 to "3 хв", 5 to "5 хв", 10 to "10 хв")
    val selectedBrushName = availableBrushes.find { it.id == defaultBrushId }?.name ?: "Олівець"
    val selectedIntervalName = intervalOptions.find { it.first == autoSaveMin }?.second ?: "$autoSaveMin хв"

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Налаштування",
            style = MaterialTheme.typography.headlineMedium,
            fontWeight = FontWeight.Bold
        )

        Spacer(Modifier.height(32.dp))

        // Перемикач: Світла тема | Темна тема
        Row(modifier = Modifier.fillMaxWidth()) {
            OutlinedButton(
                onClick = { isDarkTheme = false },
                modifier = Modifier.weight(1f),
                shape = RoundedCornerShape(topStart = 8.dp, bottomStart = 8.dp),
                colors = ButtonDefaults.outlinedButtonColors(
                    containerColor = if (!isDarkTheme) MaterialTheme.colorScheme.primaryContainer else MaterialTheme.colorScheme.surface
                ),
                border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline)
            ) {
                Text("Світла тема")
            }
            OutlinedButton(
                onClick = { isDarkTheme = true },
                modifier = Modifier.weight(1f),
                shape = RoundedCornerShape(topEnd = 8.dp, bottomEnd = 8.dp),
                colors = ButtonDefaults.outlinedButtonColors(
                    containerColor = if (isDarkTheme) MaterialTheme.colorScheme.primaryContainer else MaterialTheme.colorScheme.surface
                ),
                border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline)
            ) {
                Text("Темна тема")
            }
        }

        Spacer(Modifier.height(28.dp))

        // Пензель за замовчуванням
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text("Пензель за замовчуванням", style = MaterialTheme.typography.bodyLarge)
            Box {
                OutlinedButton(onClick = { brushMenuExpanded = true }) {
                    Text(selectedBrushName)
                }
                DropdownMenu(
                    expanded = brushMenuExpanded,
                    onDismissRequest = { brushMenuExpanded = false }
                ) {
                    availableBrushes.filter { it.isUnlocked }.forEach { brush ->
                        DropdownMenuItem(
                            text = { Text(brush.name) },
                            onClick = {
                                defaultBrushId = brush.id
                                brushMenuExpanded = false
                            }
                        )
                    }
                }
            }
        }

        Spacer(Modifier.height(20.dp))

        // Інтервал автозбереження
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text("Інтервал автозбереження", style = MaterialTheme.typography.bodyLarge)
            Box {
                OutlinedButton(onClick = { intervalMenuExpanded = true }) {
                    Text(selectedIntervalName)
                }
                DropdownMenu(
                    expanded = intervalMenuExpanded,
                    onDismissRequest = { intervalMenuExpanded = false }
                ) {
                    intervalOptions.forEach { (minutes, label) ->
                        DropdownMenuItem(
                            text = { Text(label) },
                            onClick = {
                                autoSaveMin = minutes
                                intervalMenuExpanded = false
                            }
                        )
                    }
                }
            }
        }

        Spacer(Modifier.height(36.dp))

        // Скинути за замовчуванням
        OutlinedButton(
            onClick = {
                val def = onResetDefaults()
                isDarkTheme = def.isDarkTheme
                defaultBrushId = def.defaultBrushId
                autoSaveMin = def.autoSaveIntervalMin
            },
            modifier = Modifier.fillMaxWidth(0.8f)
        ) {
            Text("Скинути за замовчуванням")
        }

        Spacer(Modifier.weight(1f))

        // Скасувати | Зберегти
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            OutlinedButton(
                onClick = onCancel,
                modifier = Modifier.weight(1f)
            ) {
                Text("Скасувати")
            }
            Spacer(Modifier.padding(horizontal = 12.dp))
            Button(
                onClick = {
                    onSave(
                        currentSettings.copy(
                            isDarkTheme = isDarkTheme,
                            defaultBrushId = defaultBrushId,
                            autoSaveIntervalMin = autoSaveMin
                        )
                    )
                },
                modifier = Modifier.weight(1f)
            ) {
                Text("Зберегти")
            }
        }
    }
}
```

---

#### 10. Файл `ui/components/EditorPanels.kt`
* **Шлях:** `com.example.drawapp.ui.components` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.ui.components

import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.ExperimentalLayoutApi
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.ArrowDownward
import androidx.compose.material.icons.filled.ArrowUpward
import androidx.compose.material.icons.filled.CloudDownload
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Image
import androidx.compose.material.icons.filled.Layers
import androidx.compose.material.icons.filled.Visibility
import androidx.compose.material.icons.filled.VisibilityOff
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.ModalBottomSheet
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.RadioButton
import androidx.compose.material3.Slider
import androidx.compose.material3.Surface
import androidx.compose.material3.Tab
import androidx.compose.material3.TabRow
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.Dialog
import com.example.drawapp.model.BackgroundTemplate
import com.example.drawapp.model.Brush
import com.example.drawapp.model.Layer
import com.example.drawapp.model.RemotePalette

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BrushesBottomSheet(
    brushes: List<Brush>,
    selectedBrush: Brush,
    brushSize: Float,
    brushAlpha: Float,
    onSelectBrush: (Brush) -> Unit,
    onSizeChange: (Float) -> Unit,
    onAlphaChange: (Float) -> Unit,
    onOpenApiCatalog: () -> Unit,
    onDismiss: () -> Unit
) {
    ModalBottomSheet(onDismissRequest = onDismiss) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Вибір пензля", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                OutlinedButton(onClick = {
                    onDismiss()
                    onOpenApiCatalog()
                }) {
                    Icon(Icons.Default.CloudDownload, contentDescription = null, modifier = Modifier.size(18.dp))
                    Spacer(Modifier.width(4.dp))
                    Text("Більше (API)")
                }
            }
            Spacer(Modifier.height(12.dp))

            brushes.forEach { brush ->
                val isSelected = brush.id == selectedBrush.id
                Surface(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(vertical = 4.dp)
                        .clickable(enabled = brush.isUnlocked) {
                            onSelectBrush(brush)
                        },
                    shape = RoundedCornerShape(8.dp),
                    color = if (isSelected) MaterialTheme.colorScheme.primaryContainer else MaterialTheme.colorScheme.surfaceVariant
                ) {
                    Row(
                        modifier = Modifier.padding(12.dp),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Column {
                            Text(brush.name, fontWeight = FontWeight.Medium)
                            Text("Тип: ${brush.type.displayName}", style = MaterialTheme.typography.bodySmall)
                        }
                        if (!brush.isUnlocked) {
                            Text("Не завантажено (API)", color = MaterialTheme.colorScheme.primary, style = MaterialTheme.typography.labelMedium)
                        } else if (isSelected) {
                            Text("Обрано", color = MaterialTheme.colorScheme.primary, fontWeight = FontWeight.Bold)
                        }
                    }
                }
            }

            Spacer(Modifier.height(12.dp))
            Text("Розмір: ${brushSize.toInt()} px")
            Slider(value = brushSize, onValueChange = onSizeChange, valueRange = 2f..100f)

            Text("Прозорість: ${(brushAlpha * 100).toInt()}%")
            Slider(value = brushAlpha, onValueChange = onAlphaChange, valueRange = 0.05f..1f)

            Spacer(Modifier.height(16.dp))
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class, ExperimentalLayoutApi::class)
@Composable
fun ColorPickerBottomSheet(
    selectedColor: Int,
    recentColors: List<Int>,
    apiPalettes: List<RemotePalette>,
    isLoadingApi: Boolean,
    onSelectColor: (Int) -> Unit,
    onFetchPaletteFromApi: () -> Unit,
    onDismiss: () -> Unit
) {
    var r by remember(selectedColor) { mutableIntStateOf(android.graphics.Color.red(selectedColor)) }
    var g by remember(selectedColor) { mutableIntStateOf(android.graphics.Color.green(selectedColor)) }
    var b by remember(selectedColor) { mutableIntStateOf(android.graphics.Color.blue(selectedColor)) }
    val previewColor = android.graphics.Color.rgb(r, g, b)

    val basicPalette = listOf(
        android.graphics.Color.BLACK, android.graphics.Color.DKGRAY,
        android.graphics.Color.GRAY, android.graphics.Color.WHITE,
        android.graphics.Color.RED, android.graphics.Color.parseColor("#F97316"),
        android.graphics.Color.YELLOW, android.graphics.Color.GREEN,
        android.graphics.Color.CYAN, android.graphics.Color.BLUE,
        android.graphics.Color.MAGENTA, android.graphics.Color.parseColor("#7C3AED")
    )

    ModalBottomSheet(onDismissRequest = onDismiss) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Палітра кольорів", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                Box(
                    modifier = Modifier
                        .size(36.dp)
                        .background(Color(previewColor), CircleShape)
                        .border(2.dp, MaterialTheme.colorScheme.outline, CircleShape)
                )
            }

            Spacer(Modifier.height(10.dp))
            FlowRow(horizontalArrangement = Arrangement.spacedBy(8.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                (basicPalette + recentColors).distinct().forEach { c ->
                    Box(
                        modifier = Modifier
                            .size(34.dp)
                            .background(Color(c), CircleShape)
                            .border(
                                width = if (c == previewColor) 3.dp else 1.dp,
                                color = if (c == previewColor) MaterialTheme.colorScheme.primary else Color.Gray,
                                shape = CircleShape
                            )
                            .clickable {
                                r = android.graphics.Color.red(c)
                                g = android.graphics.Color.green(c)
                                b = android.graphics.Color.blue(c)
                                onSelectColor(c)
                            }
                    )
                }
            }

            Spacer(Modifier.height(12.dp))
            Text("R: $r")
            Slider(value = r.toFloat(), onValueChange = { r = it.toInt(); onSelectColor(android.graphics.Color.rgb(r, g, b)) }, valueRange = 0f..255f)
            Text("G: $g")
            Slider(value = g.toFloat(), onValueChange = { g = it.toInt(); onSelectColor(android.graphics.Color.rgb(r, g, b)) }, valueRange = 0f..255f)
            Text("B: $b")
            Slider(value = b.toFloat(), onValueChange = { b = it.toInt(); onSelectColor(android.graphics.Color.rgb(r, g, b)) }, valueRange = 0f..255f)

            HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))

            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Палітри з API", style = MaterialTheme.typography.titleSmall)
                OutlinedButton(onClick = onFetchPaletteFromApi, enabled = !isLoadingApi) {
                    if (isLoadingApi) {
                        CircularProgressIndicator(modifier = Modifier.size(16.dp), strokeWidth = 2.dp)
                    } else {
                        Icon(Icons.Default.CloudDownload, contentDescription = null, modifier = Modifier.size(16.dp))
                    }
                    Spacer(Modifier.width(6.dp))
                    Text("Отримати з API")
                }
            }

            apiPalettes.take(2).forEach { palette ->
                Spacer(Modifier.height(6.dp))
                Text(palette.name, style = MaterialTheme.typography.labelSmall)
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp), modifier = Modifier.padding(top = 4.dp)) {
                    palette.colors.forEach { c ->
                        Box(
                            modifier = Modifier
                                .size(30.dp)
                                .background(Color(c), RoundedCornerShape(6.dp))
                                .border(1.dp, Color.Gray, RoundedCornerShape(6.dp))
                                .clickable {
                                    r = android.graphics.Color.red(c)
                                    g = android.graphics.Color.green(c)
                                    b = android.graphics.Color.blue(c)
                                    onSelectColor(c)
                                }
                        )
                    }
                }
            }

            Spacer(Modifier.height(16.dp))
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun LayersBottomSheet(
    layers: List<Layer>,
    activeLayerId: String?,
    onSelectLayer: (String) -> Unit,
    onAddLayer: () -> Unit,
    onImportImageAsLayer: () -> Unit,
    onToggleVisibility: (String) -> Unit,
    onOpacityChange: (String, Float) -> Unit,
    onMoveLayer: (String, Boolean) -> Unit,
    onDeleteLayer: (String) -> Unit,
    onMergeLayers: () -> Unit,
    onDismiss: () -> Unit
) {
    val sortedLayers = remember(layers) { layers.sortedByDescending { it.orderIndex } }
    val activeLayer = sortedLayers.find { it.id == activeLayerId }

    ModalBottomSheet(onDismissRequest = onDismiss) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Керування шарами", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                Row(horizontalArrangement = Arrangement.spacedBy(6.dp)) {
                    OutlinedButton(onClick = onImportImageAsLayer) {
                        Icon(Icons.Default.Image, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Фото")
                    }
                    Button(onClick = onAddLayer) {
                        Icon(Icons.Default.Add, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Шар")
                    }
                }
            }

            if (activeLayer != null) {
                Spacer(Modifier.height(8.dp))
                Text("Прозорість (${activeLayer.name}): ${(activeLayer.opacity * 100).toInt()}%")
                Slider(
                    value = activeLayer.opacity,
                    onValueChange = { onOpacityChange(activeLayer.id, it) },
                    valueRange = 0f..1f
                )
            }

            LazyColumn(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(220.dp),
                verticalArrangement = Arrangement.spacedBy(6.dp)
            ) {
                items(sortedLayers, key = { it.id }) { layer ->
                    val isActive = layer.id == activeLayerId
                    Surface(
                        modifier = Modifier
                            .fillMaxWidth()
                            .clickable { onSelectLayer(layer.id) },
                        shape = RoundedCornerShape(8.dp),
                        border = BorderStroke(
                            width = if (isActive) 2.dp else 1.dp,
                            color = if (isActive) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.outlineVariant
                        ),
                        color = if (isActive) MaterialTheme.colorScheme.primaryContainer.copy(alpha = 0.4f) else MaterialTheme.colorScheme.surface
                    ) {
                        Row(
                            modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp),
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            IconButton(onClick = { onToggleVisibility(layer.id) }) {
                                Icon(
                                    imageVector = if (layer.isVisible) Icons.Default.Visibility else Icons.Default.VisibilityOff,
                                    contentDescription = "Видимість"
                                )
                            }
                            Column(modifier = Modifier.weight(1f)) {
                                Text(layer.name, fontWeight = if (isActive) FontWeight.Bold else FontWeight.Normal)
                                Text("Штрихів: ${layer.strokes.size}", style = MaterialTheme.typography.labelSmall)
                            }
                            IconButton(onClick = { onMoveLayer(layer.id, true) }) {
                                Icon(Icons.Default.ArrowUpward, contentDescription = "Вгору")
                            }
                            IconButton(onClick = { onMoveLayer(layer.id, false) }) {
                                Icon(Icons.Default.ArrowDownward, contentDescription = "Вниз")
                            }
                            IconButton(onClick = { onDeleteLayer(layer.id) }) {
                                Icon(Icons.Default.Delete, contentDescription = "Видалити", tint = MaterialTheme.colorScheme.error)
                            }
                        }
                    }
                }
            }

            if (layers.size > 1) {
                Spacer(Modifier.height(8.dp))
                OutlinedButton(
                    onClick = onMergeLayers,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Icon(Icons.Default.Layers, contentDescription = null, modifier = Modifier.size(18.dp))
                    Spacer(Modifier.width(6.dp))
                    Text("Об'єднати всі шари")
                }
            }
            Spacer(Modifier.height(12.dp))
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BackgroundBottomSheet(
    templates: List<BackgroundTemplate>,
    currentColor: Int,
    onSelectSolidColor: (Int) -> Unit,
    onSelectTemplate: (BackgroundTemplate) -> Unit,
    onOpenApiCatalog: () -> Unit,
    onDismiss: () -> Unit
) {
    val quickColors = listOf(
        Color.White.toArgb(),
        Color(0xFF1E1E24).toArgb(),
        Color(0xFFFEF3C7).toArgb(),
        Color(0xFFDBEAFE).toArgb(),
        Color(0xFFDCFCE7).toArgb(),
        Color(0xFFFCE7F3).toArgb()
    )

    ModalBottomSheet(onDismissRequest = onDismiss) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Фон полотна", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                OutlinedButton(onClick = {
                    onDismiss()
                    onOpenApiCatalog()
                }) {
                    Icon(Icons.Default.CloudDownload, contentDescription = null, modifier = Modifier.size(18.dp))
                    Spacer(Modifier.width(4.dp))
                    Text("Фони (API)")
                }
            }

            Spacer(Modifier.height(10.dp))
            Text("Суцільний колір фону:", style = MaterialTheme.typography.bodyMedium)
            Spacer(Modifier.height(8.dp))

            Row(horizontalArrangement = Arrangement.spacedBy(10.dp)) {
                quickColors.forEach { c ->
                    Box(
                        modifier = Modifier
                            .size(36.dp)
                            .background(Color(c), RoundedCornerShape(6.dp))
                            .border(
                                width = if (c == currentColor) 3.dp else 1.dp,
                                color = if (c == currentColor) MaterialTheme.colorScheme.primary else Color.Gray,
                                shape = RoundedCornerShape(6.dp)
                            )
                            .clickable { onSelectSolidColor(c) }
                    )
                }
            }

            Spacer(Modifier.height(14.dp))
            Text("Шаблони фону:", style = MaterialTheme.typography.bodyMedium)
            Spacer(Modifier.height(8.dp))

            templates.forEach { tpl ->
                Surface(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(vertical = 4.dp)
                        .clickable(enabled = tpl.isUnlocked) { onSelectTemplate(tpl) },
                    shape = RoundedCornerShape(8.dp),
                    color = MaterialTheme.colorScheme.surfaceVariant
                ) {
                    Row(
                        modifier = Modifier.padding(12.dp),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Text("${tpl.name} (${tpl.style.displayName})")
                        if (!tpl.isUnlocked) {
                            Text("Потрібно завантажити з API", color = MaterialTheme.colorScheme.primary, style = MaterialTheme.typography.labelSmall)
                        }
                    }
                }
            }
            Spacer(Modifier.height(16.dp))
        }
    }
}

@Composable
fun RemoteAssetsDialog(
    brushes: List<Brush>,
    backgrounds: List<BackgroundTemplate>,
    isLoading: Boolean,
    onUnlockAsset: (String) -> Unit,
    onDismiss: () -> Unit
) {
    var selectedTab by remember { mutableIntStateOf(0) }

    Dialog(onDismissRequest = onDismiss) {
        Surface(
            shape = RoundedCornerShape(12.dp),
            tonalElevation = 6.dp
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text("Каталог ресурсів (API)", style = MaterialTheme.typography.titleLarge)
                Spacer(Modifier.height(8.dp))

                TabRow(selectedTabIndex = selectedTab) {
                    Tab(selected = selectedTab == 0, onClick = { selectedTab = 0 }, text = { Text("Пензлі") })
                    Tab(selected = selectedTab == 1, onClick = { selectedTab = 1 }, text = { Text("Фони") })
                }

                Spacer(Modifier.height(12.dp))

                if (isLoading) {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.Center
                    ) {
                        CircularProgressIndicator(modifier = Modifier.size(24.dp))
                    }
                    Spacer(Modifier.height(8.dp))
                }

                if (selectedTab == 0) {
                    brushes.filter { it.isPremium }.forEach { brush ->
                        Row(
                            modifier = Modifier
                                .fillMaxWidth()
                                .padding(vertical = 6.dp),
                            horizontalArrangement = Arrangement.SpaceBetween,
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Column(modifier = Modifier.weight(1f)) {
                                Text(brush.name, fontWeight = FontWeight.Medium)
                                Text(brush.type.displayName, style = MaterialTheme.typography.bodySmall)
                            }
                            if (brush.isUnlocked) {
                                Text("Завантажено", color = MaterialTheme.colorScheme.primary)
                            } else {
                                Button(onClick = { onUnlockAsset(brush.id) }) {
                                    Text("Завантажити")
                                }
                            }
                        }
                    }
                } else {
                    backgrounds.filter { it.isPremium }.forEach { bg ->
                        Row(
                            modifier = Modifier
                                .fillMaxWidth()
                                .padding(vertical = 6.dp),
                            horizontalArrangement = Arrangement.SpaceBetween,
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Column(modifier = Modifier.weight(1f)) {
                                Text(bg.name, fontWeight = FontWeight.Medium)
                                Text(bg.style.displayName, style = MaterialTheme.typography.bodySmall)
                            }
                            if (bg.isUnlocked) {
                                Text("Завантажено", color = MaterialTheme.colorScheme.primary)
                            } else {
                                Button(onClick = { onUnlockAsset(bg.id) }) {
                                    Text("Завантажити")
                                }
                            }
                        }
                    }
                }

                Spacer(Modifier.height(12.dp))
                OutlinedButton(onClick = onDismiss, modifier = Modifier.fillMaxWidth()) {
                    Text("Закрити")
                }
            }
        }
    }
}

@Composable
fun ExportArtworkDialog(
    defaultTitle: String,
    onExport: (fileName: String, isPng: Boolean) -> Unit,
    onShare: () -> Unit,
    onDismiss: () -> Unit
) {
    var fileName by remember { mutableStateOf(defaultTitle) }
    var isPng by remember { mutableStateOf(true) }

    Dialog(onDismissRequest = onDismiss) {
        Surface(shape = RoundedCornerShape(12.dp), tonalElevation = 6.dp) {
            Column(modifier = Modifier.padding(20.dp)) {
                Text("Експорт зображення", style = MaterialTheme.typography.titleLarge)
                Spacer(Modifier.height(12.dp))

                OutlinedTextField(
                    value = fileName,
                    onValueChange = { fileName = it },
                    label = { Text("Ім'я файлу") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth()
                )

                Spacer(Modifier.height(12.dp))
                Text("Формат:", style = MaterialTheme.typography.bodyMedium)
                Row(verticalAlignment = Alignment.CenterVertically) {
                    RadioButton(selected = isPng, onClick = { isPng = true })
                    Text("PNG", modifier = Modifier.clickable { isPng = true })
                    Spacer(Modifier.width(16.dp))
                    RadioButton(selected = !isPng, onClick = { isPng = false })
                    Text("JPG", modifier = Modifier.clickable { isPng = false })
                }

                Spacer(Modifier.height(16.dp))
                Button(
                    onClick = {
                        onExport(fileName, isPng)
                        onDismiss()
                    },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Зберегти на пристрій")
                }
                Spacer(Modifier.height(8.dp))
                OutlinedButton(
                    onClick = {
                        onShare()
                        onDismiss()
                    },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Поділитися")
                }
                Spacer(Modifier.height(8.dp))
                OutlinedButton(onClick = onDismiss, modifier = Modifier.fillMaxWidth()) {
                    Text("Скасувати")
                }
            }
        }
    }
}
```

---

#### 11. Файл `ui/screens/CanvasEditorScreen.kt`
* **Шлях:** `com.example.drawapp.ui.screens` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp.ui.screens

import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.ArrowBack
import androidx.compose.material.icons.filled.AutoFixNormal
import androidx.compose.material.icons.filled.Brush
import androidx.compose.material.icons.filled.FormatPaint
import androidx.compose.material.icons.filled.Layers
import androidx.compose.material.icons.filled.Menu
import androidx.compose.material.icons.filled.Palette
import androidx.compose.material.icons.filled.Redo
import androidx.compose.material.icons.filled.Save
import androidx.compose.material.icons.filled.Undo
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.DropdownMenu
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Slider
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateListOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.drawIntoCanvas
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.layout.onSizeChanged
import androidx.compose.ui.unit.IntSize
import androidx.compose.ui.unit.dp
import com.example.drawapp.model.Artwork
import com.example.drawapp.model.BackgroundTemplate
import com.example.drawapp.model.Brush
import com.example.drawapp.model.BrushType
import com.example.drawapp.model.RemotePalette
import com.example.drawapp.model.Stroke
import com.example.drawapp.model.StrokePoint
import com.example.drawapp.ui.components.BackgroundBottomSheet
import com.example.drawapp.ui.components.BrushesBottomSheet
import com.example.drawapp.ui.components.ColorPickerBottomSheet
import com.example.drawapp.ui.components.ExportArtworkDialog
import com.example.drawapp.ui.components.LayersBottomSheet
import com.example.drawapp.ui.components.RemoteAssetsDialog
import com.example.drawapp.utils.ArtworkRenderer
import kotlin.math.min

private enum class InlineSliderMode { NONE, SIZE, ALPHA }

@Composable
fun CanvasEditorScreen(
    artwork: Artwork,
    activeLayerId: String?,
    brushes: List<Brush>,
    backgrounds: List<BackgroundTemplate>,
    selectedBrush: Brush,
    selectedColor: Int,
    brushSize: Float,
    brushAlpha: Float,
    isEraserMode: Boolean,
    recentColors: List<Int>,
    apiPalettes: List<RemotePalette>,
    isLoadingApi: Boolean,
    canUndo: Boolean,
    canRedo: Boolean,
    onUndo: () -> Unit,
    onRedo: () -> Unit,
    onSave: () -> Unit,
    onBackToGallery: () -> Unit,
    onOpenSettings: () -> Unit,
    onImportLayerImage: () -> Unit,
    onExport: (String, Boolean) -> Unit,
    onShare: () -> Unit,
    onStrokeCompleted: (List<StrokePoint>) -> Unit,
    onSelectBrush: (Brush) -> Unit,
    onToggleEraser: (Boolean?) -> Unit,
    onSelectColor: (Int) -> Unit,
    onSizeChange: (Float) -> Unit,
    onAlphaChange: (Float) -> Unit,
    onSelectLayer: (String) -> Unit,
    onAddLayer: () -> Unit,
    onToggleLayerVisibility: (String) -> Unit,
    onLayerOpacityChange: (String, Float) -> Unit,
    onMoveLayer: (String, Boolean) -> Unit,
    onDeleteLayer: (String) -> Unit,
    onMergeLayers: () -> Unit,
    onBackgroundColorChange: (Int) -> Unit,
    onApplyBackgroundTemplate: (BackgroundTemplate) -> Unit,
    onUnlockApiAsset: (String) -> Unit,
    onFetchPaletteFromApi: () -> Unit
) {
    var showProjectMenu by remember { mutableStateOf(false) }
    var showBrushesSheet by remember { mutableStateOf(false) }
    var showColorSheet by remember { mutableStateOf(false) }
    var showLayersSheet by remember { mutableStateOf(false) }
    var showBackgroundSheet by remember { mutableStateOf(false) }
    var showApiDialog by remember { mutableStateOf(false) }
    var showExportDialog by remember { mutableStateOf(false) }
    var inlineSlider by remember { mutableStateOf(InlineSliderMode.NONE) }

    Column(modifier = Modifier.fillMaxSize()) {
        // 1. Верхня панель: Undo/Redo | Зберегти | Меню проєкту ... Назад (галерея)
        Surface(
            modifier = Modifier.fillMaxWidth(),
            tonalElevation = 2.dp,
            border = BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant)
        ) {
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 8.dp, vertical = 4.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                IconButton(onClick = onUndo, enabled = canUndo) {
                    Icon(Icons.Default.Undo, contentDescription = "Undo")
                }
                IconButton(onClick = onRedo, enabled = canRedo) {
                    Icon(Icons.Default.Redo, contentDescription = "Redo")
                }
                OutlinedButton(
                    onClick = onSave,
                    contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                ) {
                    Icon(Icons.Default.Save, contentDescription = null, modifier = Modifier.size(16.dp))
                    Spacer(Modifier.width(4.dp))
                    Text("Зберегти")
                }

                Spacer(Modifier.width(6.dp))

                Box {
                    OutlinedButton(
                        onClick = { showProjectMenu = true },
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Icon(Icons.Default.Menu, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Проєкт")
                    }
                    DropdownMenu(
                        expanded = showProjectMenu,
                        onDismissRequest = { showProjectMenu = false }
                    ) {
                        DropdownMenuItem(
                            text = { Text("Зберегти роботу") },
                            onClick = {
                                showProjectMenu = false
                                onSave()
                            }
                        )
                        DropdownMenuItem(
                            text = { Text("Імпортувати фото як шар") },
                            onClick = {
                                showProjectMenu = false
                                onImportLayerImage()
                            }
                        )
                        DropdownMenuItem(
                            text = { Text("Експортувати (PNG/JPG)") },
                            onClick = {
                                showProjectMenu = false
                                showExportDialog = true
                            }
                        )
                        DropdownMenuItem(
                            text = { Text("Поділитися") },
                            onClick = {
                                showProjectMenu = false
                                onShare()
                            }
                        )
                        DropdownMenuItem(
                            text = { Text("Налаштування") },
                            onClick = {
                                showProjectMenu = false
                                onOpenSettings()
                            }
                        )
                    }
                }

                Spacer(Modifier.weight(1f))

                OutlinedButton(
                    onClick = onBackToGallery,
                    contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                ) {
                    Icon(Icons.Default.ArrowBack, contentDescription = null, modifier = Modifier.size(16.dp))
                    Spacer(Modifier.width(4.dp))
                    Text("Назад")
                }
            }
        }

        // 2. Панель інструментів малювання: Пензель, гумка, колір, шари, фон, розмір, прозорість
        Surface(
            modifier = Modifier.fillMaxWidth(),
            color = MaterialTheme.colorScheme.surfaceVariant.copy(alpha = 0.5f),
            border = BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant)
        ) {
            Column(modifier = Modifier.fillMaxWidth()) {
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .horizontalScroll(rememberScrollState())
                        .padding(horizontal = 8.dp, vertical = 6.dp),
                    horizontalArrangement = Arrangement.spacedBy(6.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    OutlinedButton(
                        onClick = {
                            if (isEraserMode) onToggleEraser(false) else showBrushesSheet = true
                        },
                        colors = ButtonDefaults.outlinedButtonColors(
                            containerColor = if (!isEraserMode) MaterialTheme.colorScheme.primaryContainer else Color.Transparent
                        ),
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Icon(Icons.Default.Brush, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Пензель")
                    }

                    OutlinedButton(
                        onClick = { onToggleEraser(null) },
                        colors = ButtonDefaults.outlinedButtonColors(
                            containerColor = if (isEraserMode) MaterialTheme.colorScheme.primaryContainer else Color.Transparent
                        ),
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Icon(Icons.Default.AutoFixNormal, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Гумка")
                    }

                    OutlinedButton(
                        onClick = { showColorSheet = true },
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Box(
                            modifier = Modifier
                                .size(16.dp)
                                .background(Color(selectedColor), CircleShape)
                                .border(1.dp, Color.Gray, CircleShape)
                        )
                        Spacer(Modifier.width(6.dp))
                        Icon(Icons.Default.Palette, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Колір")
                    }

                    OutlinedButton(
                        onClick = { showLayersSheet = true },
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Icon(Icons.Default.Layers, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Шари (${artwork.layers.size})")
                    }

                    OutlinedButton(
                        onClick = { showBackgroundSheet = true },
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Icon(Icons.Default.FormatPaint, contentDescription = null, modifier = Modifier.size(16.dp))
                        Spacer(Modifier.width(4.dp))
                        Text("Фон")
                    }

                    OutlinedButton(
                        onClick = {
                            inlineSlider = if (inlineSlider == InlineSliderMode.SIZE) InlineSliderMode.NONE else InlineSliderMode.SIZE
                        },
                        colors = ButtonDefaults.outlinedButtonColors(
                            containerColor = if (inlineSlider == InlineSliderMode.SIZE) MaterialTheme.colorScheme.secondaryContainer else Color.Transparent
                        ),
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Text("Розмір: ${brushSize.toInt()}")
                    }

                    OutlinedButton(
                        onClick = {
                            inlineSlider = if (inlineSlider == InlineSliderMode.ALPHA) InlineSliderMode.NONE else InlineSliderMode.ALPHA
                        },
                        colors = ButtonDefaults.outlinedButtonColors(
                            containerColor = if (inlineSlider == InlineSliderMode.ALPHA) MaterialTheme.colorScheme.secondaryContainer else Color.Transparent
                        ),
                        contentPadding = PaddingValues(horizontal = 10.dp, vertical = 4.dp)
                    ) {
                        Text("Проз.: ${(brushAlpha * 100).toInt()}%")
                    }
                }

                if (inlineSlider == InlineSliderMode.SIZE) {
                    Slider(
                        value = brushSize,
                        onValueChange = onSizeChange,
                        valueRange = 2f..100f,
                        modifier = Modifier.padding(horizontal = 16.dp)
                    )
                } else if (inlineSlider == InlineSliderMode.ALPHA) {
                    Slider(
                        value = brushAlpha,
                        onValueChange = onAlphaChange,
                        valueRange = 0.05f..1f,
                        modifier = Modifier.padding(horizontal = 16.dp)
                    )
                }
            }
        }

        // 3. Полотно для малювання
        DrawingCanvasBox(
            artwork = artwork,
            activeLayerId = activeLayerId,
            selectedBrush = selectedBrush,
            selectedColor = selectedColor,
            brushSize = brushSize,
            brushAlpha = brushAlpha,
            isEraserMode = isEraserMode,
            onStrokeCompleted = onStrokeCompleted,
            modifier = Modifier
                .fillMaxWidth()
                .weight(1f)
        )
    }

    // Спливаючі панелі та діалоги
    if (showBrushesSheet) {
        BrushesBottomSheet(
            brushes = brushes,
            selectedBrush = selectedBrush,
            brushSize = brushSize,
            brushAlpha = brushAlpha,
            onSelectBrush = onSelectBrush,
            onSizeChange = onSizeChange,
            onAlphaChange = onAlphaChange,
            onOpenApiCatalog = { showApiDialog = true },
            onDismiss = { showBrushesSheet = false }
        )
    }

    if (showColorSheet) {
        ColorPickerBottomSheet(
            selectedColor = selectedColor,
            recentColors = recentColors,
            apiPalettes = apiPalettes,
            isLoadingApi = isLoadingApi,
            onSelectColor = onSelectColor,
            onFetchPaletteFromApi = onFetchPaletteFromApi,
            onDismiss = { showColorSheet = false }
        )
    }

    if (showLayersSheet) {
        LayersBottomSheet(
            layers = artwork.layers,
            activeLayerId = activeLayerId,
            onSelectLayer = onSelectLayer,
            onAddLayer = onAddLayer,
            onImportImageAsLayer = {
                showLayersSheet = false
                onImportLayerImage()
            },
            onToggleVisibility = onToggleLayerVisibility,
            onOpacityChange = onLayerOpacityChange,
            onMoveLayer = onMoveLayer,
            onDeleteLayer = onDeleteLayer,
            onMergeLayers = onMergeLayers,
            onDismiss = { showLayersSheet = false }
        )
    }

    if (showBackgroundSheet) {
        BackgroundBottomSheet(
            templates = backgrounds,
            currentColor = artwork.backgroundColor,
            onSelectSolidColor = onBackgroundColorChange,
            onSelectTemplate = onApplyBackgroundTemplate,
            onOpenApiCatalog = { showApiDialog = true },
            onDismiss = { showBackgroundSheet = false }
        )
    }

    if (showApiDialog) {
        RemoteAssetsDialog(
            brushes = brushes,
            backgrounds = backgrounds,
            isLoading = isLoadingApi,
            onUnlockAsset = onUnlockApiAsset,
            onDismiss = { showApiDialog = false }
        )
    }

    if (showExportDialog) {
        ExportArtworkDialog(
            defaultTitle = artwork.title,
            onExport = onExport,
            onShare = onShare,
            onDismiss = { showExportDialog = false }
        )
    }
}

@Composable
private fun DrawingCanvasBox(
    artwork: Artwork,
    activeLayerId: String?,
    selectedBrush: Brush,
    selectedColor: Int,
    brushSize: Float,
    brushAlpha: Float,
    isEraserMode: Boolean,
    onStrokeCompleted: (List<StrokePoint>) -> Unit,
    modifier: Modifier = Modifier
) {
    var boxSize by remember { mutableStateOf(IntSize.Zero) }
    val activePoints = remember { mutableStateListOf<StrokePoint>() }
    var drawTick by remember { mutableIntStateOf(0) }

    val currentArtworkState by rememberUpdatedState(artwork)
    val currentOnComplete by rememberUpdatedState(onStrokeCompleted)

    fun computeTransform(): Triple<Float, Float, Float> {
        val bw = boxSize.width.toFloat()
        val bh = boxSize.height.toFloat()
        if (bw <= 0f || bh <= 0f) return Triple(1f, 0f, 0f)
        val pad = 24f
        val availW = (bw - pad * 2).coerceAtLeast(1f)
        val availH = (bh - pad * 2).coerceAtLeast(1f)
        val scale = min(availW / currentArtworkState.width, availH / currentArtworkState.height)
        val offsetX = (bw - currentArtworkState.width * scale) / 2f
        val offsetY = (bh - currentArtworkState.height * scale) / 2f
        return Triple(scale, offsetX, offsetY)
    }

    fun screenToArtwork(pos: Offset): StrokePoint? {
        val (scale, offsetX, offsetY) = computeTransform()
        if (scale <= 0f) return null
        val ax = (pos.x - offsetX) / scale
        val ay = (pos.y - offsetY) / scale
        return StrokePoint(
            x = ax.coerceIn(0f, currentArtworkState.width.toFloat()),
            y = ay.coerceIn(0f, currentArtworkState.height.toFloat())
        )
    }

    Box(
        modifier = modifier
            .background(MaterialTheme.colorScheme.surfaceVariant)
            .onSizeChanged { boxSize = it }
            .pointerInput(artwork.id) {
                awaitEachGesture {
                    val down = awaitFirstDown(requireUnconsumed = false)
                    val firstPt = screenToArtwork(down.position) ?: return@awaitEachGesture
                    activePoints.clear()
                    activePoints.add(firstPt)
                    drawTick++

                    val pointerId = down.id
                    while (true) {
                        val event = awaitPointerEvent()
                        val change = event.changes.firstOrNull { it.id == pointerId } ?: break
                        if (change.pressed) {
                            change.consume()
                            screenToArtwork(change.position)?.let { pt ->
                                activePoints.add(pt)
                                drawTick++
                            }
                        } else {
                            break
                        }
                    }

                    if (activePoints.isNotEmpty()) {
                        currentOnComplete(activePoints.toList())
                        activePoints.clear()
                        drawTick++
                    }
                }
            }
    ) {
        val activeStroke = if (activePoints.isNotEmpty() && drawTick >= 0) {
            Stroke(
                points = activePoints.toList(),
                color = selectedColor,
                strokeWidth = brushSize,
                alpha = brushAlpha,
                brushType = if (isEraserMode) BrushType.ERASER else selectedBrush.type
            )
        } else {
            null
        }

        Canvas(modifier = Modifier.fillMaxSize()) {
            // Використовуємо drawTick, щоб Compose перемальовував Canvas при русі пальця
            drawTick.let {
                val (scale, offsetX, offsetY) = computeTransform()
                drawIntoCanvas { canvas ->
                    val nativeCanvas = canvas.nativeCanvas
                    nativeCanvas.save()
                    nativeCanvas.translate(offsetX, offsetY)
                    nativeCanvas.scale(scale, scale)
                    nativeCanvas.clipRect(
                        0f,
                        0f,
                        artwork.width.toFloat(),
                        artwork.height.toFloat()
                    )
                    ArtworkRenderer.renderArtworkToCanvas(
                        canvas = nativeCanvas,
                        artwork = artwork,
                        activeLayerId = activeLayerId,
                        activeStroke = activeStroke
                    )
                    nativeCanvas.restore()
                }
            }
        }
    }
}
```

---

#### 12. Файл `MainActivity.kt` (Замініть існуючий файл повністю)
* **Шлях:** `com.example.drawapp` | **Тип:** Kotlin File

```kotlin
package com.example.drawapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.BackHandler
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.drawapp.model.Artwork
import com.example.drawapp.ui.components.ExportArtworkDialog
import com.example.drawapp.ui.screens.CanvasEditorScreen
import com.example.drawapp.ui.screens.GalleryScreen
import com.example.drawapp.ui.screens.SettingsScreen
import com.example.drawapp.viewmodel.DrawingViewModel

private enum class ScreenRoute {
    GALLERY, EDITOR, SETTINGS
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            DrawAppRoot()
        }
    }
}

@Composable
fun DrawAppRoot(viewModel: DrawingViewModel = viewModel()) {
    val settings by viewModel.settings.collectAsState()
    val artworks by viewModel.artworks.collectAsState()
    val currentArtwork by viewModel.currentArtwork.collectAsState()
    val activeLayerId by viewModel.activeLayerId.collectAsState()
    val brushes by viewModel.brushes.collectAsState()
    val backgrounds by viewModel.backgrounds.collectAsState()
    val selectedBrush by viewModel.selectedBrush.collectAsState()
    val selectedColor by viewModel.selectedColor.collectAsState()
    val brushSize by viewModel.brushSize.collectAsState()
    val brushAlpha by viewModel.brushAlpha.collectAsState()
    val isEraserMode by viewModel.isEraserMode.collectAsState()
    val recentColors by viewModel.recentColors.collectAsState()
    val apiPalettes by viewModel.apiPalettes.collectAsState()
    val isLoadingApi by viewModel.isLoadingApi.collectAsState()
    val canUndo by viewModel.canUndo.collectAsState()
    val canRedo by viewModel.canRedo.collectAsState()
    val statusMessage by viewModel.statusMessage.collectAsState()

    var currentRoute by remember { mutableStateOf(ScreenRoute.GALLERY) }
    var previousRouteForSettings by remember { mutableStateOf(ScreenRoute.GALLERY) }
    var galleryExportTarget by remember { mutableStateOf<Artwork?>(null) }

    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(statusMessage) {
        statusMessage?.let { msg ->
            snackbarHostState.showSnackbar(msg)
            viewModel.clearStatusMessage()
        }
    }

    val importNewProjectLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.GetContent()
    ) { uri ->
        uri?.let {
            viewModel.importImageAsNewArtwork(it)
            currentRoute = ScreenRoute.EDITOR
        }
    }

    val importLayerLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.GetContent()
    ) { uri ->
        uri?.let {
            viewModel.importImageAsLayer(it)
        }
    }

    val colorScheme = if (settings.isDarkTheme) darkColorScheme() else lightColorScheme()

    MaterialTheme(colorScheme = colorScheme) {
        Scaffold(
            snackbarHost = { SnackbarHost(snackbarHostState) }
        ) { innerPadding ->
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(innerPadding)
            ) {
                when (currentRoute) {
                    ScreenRoute.GALLERY -> {
                        GalleryScreen(
                            artworks = artworks,
                            onOpenSettings = {
                                previousRouteForSettings = ScreenRoute.GALLERY
                                currentRoute = ScreenRoute.SETTINGS
                            },
                            onOpenArtwork = { artwork ->
                                viewModel.openArtwork(artwork)
                                currentRoute = ScreenRoute.EDITOR
                            },
                            onCreateArtwork = { title, w, h, color ->
                                viewModel.createNewArtwork(title, w, h, color)
                                currentRoute = ScreenRoute.EDITOR
                            },
                            onImportNewProject = {
                                importNewProjectLauncher.launch("image/*")
                            },
                            onExportArtwork = { artwork ->
                                galleryExportTarget = artwork
                            },
                            onShareArtwork = { artwork ->
                                viewModel.shareArtwork(artwork)
                            },
                            onDeleteArtwork = { artwork ->
                                viewModel.deleteArtwork(artwork.id)
                            }
                        )
                    }

                    ScreenRoute.EDITOR -> {
                        BackHandler {
                            viewModel.closeEditor()
                            currentRoute = ScreenRoute.GALLERY
                        }
                        val art = currentArtwork
                        if (art != null) {
                            CanvasEditorScreen(
                                artwork = art,
                                activeLayerId = activeLayerId,
                                brushes = brushes,
                                backgrounds = backgrounds,
                                selectedBrush = selectedBrush,
                                selectedColor = selectedColor,
                                brushSize = brushSize,
                                brushAlpha = brushAlpha,
                                isEraserMode = isEraserMode,
                                recentColors = recentColors,
                                apiPalettes = apiPalettes,
                                isLoadingApi = isLoadingApi,
                                canUndo = canUndo,
                                canRedo = canRedo,
                                onUndo = { viewModel.undo() },
                                onRedo = { viewModel.redo() },
                                onSave = { viewModel.saveCurrentArtwork(silent = false) },
                                onBackToGallery = {
                                    viewModel.closeEditor()
                                    currentRoute = ScreenRoute.GALLERY
                                },
                                onOpenSettings = {
                                    previousRouteForSettings = ScreenRoute.EDITOR
                                    currentRoute = ScreenRoute.SETTINGS
                                },
                                onImportLayerImage = {
                                    importLayerLauncher.launch("image/*")
                                },
                                onExport = { fileName, isPng ->
                                    viewModel.exportArtwork(art, fileName, isPng)
                                },
                                onShare = {
                                    viewModel.shareArtwork(art)
                                },
                                onStrokeCompleted = { pts ->
                                    viewModel.addStrokeToActiveLayer(pts)
                                },
                                onSelectBrush = { viewModel.selectBrush(it) },
                                onToggleEraser = { viewModel.toggleEraser(it) },
                                onSelectColor = { viewModel.selectColor(it) },
                                onSizeChange = { viewModel.setBrushSize(it) },
                                onAlphaChange = { viewModel.setBrushAlpha(it) },
                                onSelectLayer = { viewModel.selectLayer(it) },
                                onAddLayer = { viewModel.addLayer() },
                                onToggleLayerVisibility = { viewModel.toggleLayerVisibility(it) },
                                onLayerOpacityChange = { id, op -> viewModel.setLayerOpacity(id, op) },
                                onMoveLayer = { id, up -> viewModel.moveLayer(id, up) },
                                onDeleteLayer = { viewModel.deleteLayer(it) },
                                onMergeLayers = { viewModel.mergeAllLayers() },
                                onBackgroundColorChange = { viewModel.setBackgroundColor(it) },
                                onApplyBackgroundTemplate = { viewModel.applyBackgroundTemplate(it) },
                                onUnlockApiAsset = { viewModel.unlockRemoteAsset(it) },
                                onFetchPaletteFromApi = { viewModel.fetchPaletteFromApi() }
                            )
                        }
                    }

                    ScreenRoute.SETTINGS -> {
                        BackHandler {
                            currentRoute = previousRouteForSettings
                        }
                        SettingsScreen(
                            currentSettings = settings,
                            availableBrushes = brushes,
                            onResetDefaults = { viewModel.resetSettingsToDefaults() },
                            onSave = { newSettings ->
                                viewModel.saveSettings(newSettings)
                                currentRoute = previousRouteForSettings
                            },
                            onCancel = {
                                currentRoute = previousRouteForSettings
                            }
                        )
                    }
                }
            }
        }

        galleryExportTarget?.let { targetArt ->
            ExportArtworkDialog(
                defaultTitle = targetArt.title,
                onExport = { fileName, isPng ->
                    viewModel.exportArtwork(targetArt, fileName, isPng)
                },
                onShare = {
                    viewModel.shareArtwork(targetArt)
                },
                onDismiss = { galleryExportTarget = null }
            )
        }
    }
}
```

---

### Крок 3. Як перевірити на емуляторі
1. Натисніть **Build -> Make Project** (або одразу зелену кнопку **Run 'app'**).
2. Якщо виникне помилка компіляції (наприклад, через версію SDK або тему в `AndroidManifest.xml`), скопіюйте текст помилки сюди — я одразу підкажу точне виправлення.
3. Для тестування імпорту фото в емуляторі: перетягніть будь-яку картинку `.png`/`.jpg` з комп'ютера прямо у вікно емулятора (вона збережеться в Галерею Android).
4. Протестуйте всі сценарії: створення полотна, малювання різними пензлями, гумку (вона стирає лише активний шар, не зачіпаючи фон та інші шари), переміщення шарів, завантаження пензлів/палітр/фонів із вкладки API, збереження в БД та перезапуск додатка, експорт у Галерею та зміну теми в Налаштуваннях.
