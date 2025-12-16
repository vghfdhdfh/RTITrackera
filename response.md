# RTI Tracker - Complete Android Application

I'll build a comprehensive native Android application for managing RTI applications. This is a substantial project, so I'll create a well-structured, production-ready codebase.

## Project Structure

```
RTITracker/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/rtitracker/
│   │   │   │   ├── RTITrackerApplication.kt
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/
│   │   │   │   │   │   ├── RTIDatabase.kt
│   │   │   │   │   │   ├── dao/
│   │   │   │   │   │   │   ├── RTIDao.kt
│   │   │   │   │   │   │   ├── DocumentDao.kt
│   │   │   │   │   │   │   └── AppealDao.kt
│   │   │   │   │   │   └── converters/
│   │   │   │   │   │       └── Converters.kt
│   │   │   │   │   ├── model/
│   │   │   │   │   │   ├── RTIApplication.kt
│   │   │   │   │   │   ├── Document.kt
│   │   │   │   │   │   ├── Appeal.kt
│   │   │   │   │   │   ├── RTIStatus.kt
│   │   │   │   │   │   ├── FilingMode.kt
│   │   │   │   │   │   └── CICDirectory.kt
│   │   │   │   │   ├── repository/
│   │   │   │   │   │   ├── RTIRepository.kt
│   │   │   │   │   │   └── DocumentRepository.kt
│   │   │   │   │   └── preferences/
│   │   │   │   │       └── PreferencesManager.kt
│   │   │   │   ├── domain/
│   │   │   │   │   ├── usecase/
│   │   │   │   │   │   ├── CalculateDeadlinesUseCase.kt
│   │   │   │   │   │   ├── GetDashboardStatsUseCase.kt
│   │   │   │   │   │   └── ExportRTIUseCase.kt
│   │   │   │   │   └── util/
│   │   │   │   │       ├── DateCalculator.kt
│   │   │   │   │       └── RTIActConstants.kt
│   │   │   │   ├── ui/
│   │   │   │   │   ├── theme/
│   │   │   │   │   │   ├── Color.kt
│   │   │   │   │   │   ├── Theme.kt
│   │   │   │   │   │   └── Type.kt
│   │   │   │   │   ├── navigation/
│   │   │   │   │   │   └── RTINavigation.kt
│   │   │   │   │   ├── components/
│   │   │   │   │   │   ├── RTICard.kt
│   │   │   │   │   │   ├── StatusBadge.kt
│   │   │   │   │   │   ├── CountdownTimer.kt
│   │   │   │   │   │   ├── DocumentItem.kt
│   │   │   │   │   │   ├── TimelineView.kt
│   │   │   │   │   │   └── FilterChips.kt
│   │   │   │   │   ├── screens/
│   │   │   │   │   │   ├── dashboard/
│   │   │   │   │   │   │   ├── DashboardScreen.kt
│   │   │   │   │   │   │   └── DashboardViewModel.kt
│   │   │   │   │   │   ├── rtilist/
│   │   │   │   │   │   │   ├── RTIListScreen.kt
│   │   │   │   │   │   │   └── RTIListViewModel.kt
│   │   │   │   │   │   ├── rtidetail/
│   │   │   │   │   │   │   ├── RTIDetailScreen.kt
│   │   │   │   │   │   │   └── RTIDetailViewModel.kt
│   │   │   │   │   │   ├── addrti/
│   │   │   │   │   │   │   ├── AddRTIScreen.kt
│   │   │   │   │   │   │   └── AddRTIViewModel.kt
│   │   │   │   │   │   ├── appeals/
│   │   │   │   │   │   │   ├── AppealScreen.kt
│   │   │   │   │   │   │   └── AppealViewModel.kt
│   │   │   │   │   │   ├── documents/
│   │   │   │   │   │   │   ├── DocumentsScreen.kt
│   │   │   │   │   │   │   └── DocumentsViewModel.kt
│   │   │   │   │   │   ├── directory/
│   │   │   │   │   │   │   ├── CICDirectoryScreen.kt
│   │   │   │   │   │   │   └── CICDirectoryViewModel.kt
│   │   │   │   │   │   ├── templates/
│   │   │   │   │   │   │   ├── TemplatesScreen.kt
│   │   │   │   │   │   │   └── TemplatesViewModel.kt
│   │   │   │   │   │   └── settings/
│   │   │   │   │   │       ├── SettingsScreen.kt
│   │   │   │   │   │       └── SettingsViewModel.kt
│   │   │   │   │   └── MainActivity.kt
│   │   │   │   ├── service/
│   │   │   │   │   ├── NotificationService.kt
│   │   │   │   │   └── ReminderWorker.kt
│   │   │   │   └── di/
│   │   │   │       └── AppModule.kt
│   │   │   ├── res/
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   └── colors.xml
│   │   │   │   ├── drawable/
│   │   │   │   └── xml/
│   │   │   │       ├── backup_rules.xml
│   │   │   │       └── file_paths.xml
│   │   │   └── AndroidManifest.xml
│   │   └── build.gradle.kts
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
└── settings.gradle.kts
```

## Core Files Implementation

### settings.gradle.kts
```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "RTITracker"
include(":app")
```

### build.gradle.kts (Project Level)
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.ksp) apply false
}
```

### gradle/libs.versions.toml
```toml
[versions]
agp = "8.2.0"
kotlin = "1.9.20"
coreKtx = "1.12.0"
lifecycleRuntimeKtx = "2.7.0"
activityCompose = "1.8.2"
composeBom = "2024.02.00"
navigationCompose = "2.7.6"
roomRuntime = "2.6.1"
hilt = "2.50"
hiltNavigationCompose = "1.1.0"
workRuntimeKtx = "2.9.0"
datastorePreferences = "1.0.0"
coilCompose = "2.5.0"
ksp = "1.9.20-1.0.14"
material3 = "1.2.0"
coroutines = "1.7.3"
accompanist = "0.32.0"
documentfile = "1.0.1"
itext = "7.2.5"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycleRuntimeKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-ui-test-manifest = { group = "androidx.compose.ui", name = "ui-test-manifest" }
androidx-material3 = { group = "androidx.compose.material3", name = "material3", version.ref = "material3" }
androidx-material-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
androidx-room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "roomRuntime" }
androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "roomRuntime" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "roomRuntime" }
androidx-work-runtime-ktx = { group = "androidx.work", name = "work-runtime-ktx", version.ref = "workRuntimeKtx" }
androidx-hilt-work = { group = "androidx.hilt", name = "hilt-work", version.ref = "hiltNavigationCompose" }
androidx-hilt-compiler = { group = "androidx.hilt", name = "hilt-compiler", version.ref = "hiltNavigationCompose" }
androidx-datastore-preferences = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastorePreferences" }
androidx-documentfile = { group = "androidx.documentfile", name = "documentfile", version.ref = "documentfile" }
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-android-compiler = { group = "com.google.dagger", name = "hilt-android-compiler", version.ref = "hilt" }
hilt-navigation-compose = { group = "androidx.hilt", name = "hilt-navigation-compose", version.ref = "hiltNavigationCompose" }
coil-compose = { group = "io.coil-kt", name = "coil-compose", version.ref = "coilCompose" }
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
accompanist-permissions = { group = "com.google.accompanist", name = "accompanist-permissions", version.ref = "accompanist" }
itext-core = { group = "com.itextpdf", name = "itext7-core", version.ref = "itext" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

### app/build.gradle.kts
```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.hilt)
    alias(libs.plugins.ksp)
}

android {
    namespace = "com.rtitracker"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.rtitracker"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        vectorDrawables {
            useSupportLibrary = true
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
    buildFeatures {
        compose = true
    }
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.4"
    }
    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
            excludes += "/META-INF/DEPENDENCIES"
        }
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.activity.compose)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.material.icons.extended)
    implementation(libs.androidx.navigation.compose)

    // Room
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)

    // Hilt
    implementation(libs.hilt.android)
    ksp(libs.hilt.android.compiler)
    implementation(libs.hilt.navigation.compose)
    implementation(libs.androidx.hilt.work)
    ksp(libs.androidx.hilt.compiler)

    // WorkManager
    implementation(libs.androidx.work.runtime.ktx)

    // DataStore
    implementation(libs.androidx.datastore.preferences)

    // Coil
    implementation(libs.coil.compose)

    // Coroutines
    implementation(libs.kotlinx.coroutines.android)

    // Accompanist
    implementation(libs.accompanist.permissions)

    // DocumentFile
    implementation(libs.androidx.documentfile)

    debugImplementation(libs.androidx.ui.tooling)
    debugImplementation(libs.androidx.ui.test.manifest)
}
```

### AndroidManifest.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="29"
        tools:ignore="ScopedStorage" />
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />

    <application
        android:name=".RTITrackerApplication"
        android:allowBackup="true"
        android:dataExtractionRules="@xml/backup_rules"
        android:fullBackupContent="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.RTITracker"
        tools:targetApi="31">
        
        <activity
            android:name=".ui.MainActivity"
            android:exported="true"
            android:theme="@style/Theme.RTITracker">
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

        <receiver
            android:name=".service.BootReceiver"
            android:enabled="true"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>
        </receiver>

        <service
            android:name="androidx.work.impl.foreground.SystemForegroundService"
            android:foregroundServiceType="dataSync"
            tools:node="merge" />

    </application>

</manifest>
```

### res/xml/file_paths.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <files-path name="rti_documents" path="documents/" />
    <cache-path name="rti_cache" path="." />
    <external-files-path name="rti_external" path="." />
</paths>
```

### res/xml/backup_rules.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<full-backup-content>
    <include domain="database" path="." />
    <include domain="sharedpref" path="." />
    <include domain="file" path="documents/" />
</full-backup-content>
```

### res/values/strings.xml
```xml
<resources>
    <string name="app_name">RTI Tracker</string>
    <string name="dashboard">Dashboard</string>
    <string name="my_rtis">My RTIs</string>
    <string name="add_rti">Add RTI</string>
    <string name="documents">Documents</string>
    <string name="templates">Templates</string>
    <string name="directory">CIC Directory</string>
    <string name="settings">Settings</string>
    
    <!-- RTI Status -->
    <string name="status_filed">Filed</string>
    <string name="status_reply_received">Reply Received</string>
    <string name="status_no_reply">No Reply</string>
    <string name="status_first_appeal_filed">First Appeal Filed</string>
    <string name="status_faa_order_received">FAA Order Received</string>
    <string name="status_second_appeal_filed">Second Appeal Filed</string>
    <string name="status_closed">Closed</string>
    
    <!-- Filing Mode -->
    <string name="mode_online">Online</string>
    <string name="mode_post">Post</string>
    <string name="mode_hand_delivery">Hand Delivery</string>
    
    <!-- Notifications -->
    <string name="notification_channel_name">RTI Reminders</string>
    <string name="notification_channel_description">Notifications for RTI deadlines and reminders</string>
    
    <!-- Dashboard Stats -->
    <string name="total_rtis">Total RTIs</string>
    <string name="pending_responses">Pending</string>
    <string name="overdue_rtis">Overdue</string>
    <string name="under_appeal">Under Appeal</string>
    
    <!-- Form Labels -->
    <string name="public_authority">Public Authority</string>
    <string name="department">Department / Office</string>
    <string name="pio_name">PIO Name</string>
    <string name="pio_designation">PIO Designation</string>
    <string name="filing_date">Date of Filing</string>
    <string name="filing_mode">Mode of Filing</string>
    <string name="reference_number">RTI Reference Number</string>
    <string name="subject">Subject</string>
    <string name="description">Brief Description</string>
    <string name="life_liberty_case">Life &amp; Liberty Case (48 hours deadline)</string>
    
    <!-- Deadlines -->
    <string name="pio_response_deadline">PIO Response Deadline</string>
    <string name="first_appeal_deadline">First Appeal Deadline</string>
    <string name="second_appeal_deadline">Second Appeal Deadline</string>
    <string name="days_remaining">%d days remaining</string>
    <string name="days_overdue">%d days overdue</string>
    <string name="hours_remaining">%d hours remaining</string>
    
    <!-- Actions -->
    <string name="save">Save</string>
    <string name="cancel">Cancel</string>
    <string name="delete">Delete</string>
    <string name="edit">Edit</string>
    <string name="export_pdf">Export as PDF</string>
    <string name="attach_document">Attach Document</string>
    <string name="file_appeal">File Appeal</string>
    <string name="mark_as_received">Mark Reply Received</string>
    <string name="mark_closed">Mark as Closed</string>
    
    <!-- Templates -->
    <string name="first_appeal_template">First Appeal Template</string>
    <string name="second_appeal_template">Second Appeal Template</string>
</resources>
```

### res/values/colors.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="primary">#1565C0</color>
    <color name="primary_variant">#0D47A1</color>
    <color name="secondary">#FF6F00</color>
    <color name="background">#FAFAFA</color>
    <color name="surface">#FFFFFF</color>
    <color name="error">#D32F2F</color>
    <color name="success">#388E3C</color>
    <color name="warning">#F57C00</color>
    <color name="on_primary">#FFFFFF</color>
    <color name="on_secondary">#FFFFFF</color>
    <color name="on_background">#212121</color>
    <color name="on_surface">#212121</color>
</resources>
```

### res/values/themes.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.RTITracker" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:statusBarColor">@color/primary</item>
        <item name="android:navigationBarColor">@color/background</item>
    </style>
</resources>
```

Now let's implement the core Kotlin files:

### RTITrackerApplication.kt
```kotlin
package com.rtitracker

import android.app.Application
import android.app.NotificationChannel
import android.app.NotificationManager
import android.os.Build
import androidx.hilt.work.HiltWorkerFactory
import androidx.work.Configuration
import dagger.hilt.android.HiltAndroidApp
import javax.inject.Inject

@HiltAndroidApp
class RTITrackerApplication : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override fun onCreate() {
        super.onCreate()
        createNotificationChannel()
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                NOTIFICATION_CHANNEL_ID,
                getString(R.string.notification_channel_name),
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = getString(R.string.notification_channel_description)
                enableVibration(true)
            }

            val notificationManager = getSystemService(NotificationManager::class.java)
            notificationManager.createNotificationChannel(channel)
        }
    }

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()

    companion object {
        const val NOTIFICATION_CHANNEL_ID = "rti_reminders"
    }
}
```

### data/model/RTIStatus.kt
```kotlin
package com.rtitracker.data.model

enum class RTIStatus(val displayName: String, val order: Int) {
    FILED("Filed", 1),
    REPLY_RECEIVED("Reply Received", 2),
    NO_REPLY("No Reply", 3),
    FIRST_APPEAL_FILED("First Appeal Filed", 4),
    FAA_ORDER_RECEIVED("FAA Order Received", 5),
    SECOND_APPEAL_FILED("Second Appeal Filed", 6),
    CLOSED("Closed", 7);

    companion object {
        fun fromString(value: String): RTIStatus {
            return entries.find { it.name == value } ?: FILED
        }
    }
}
```

### data/model/FilingMode.kt
```kotlin
package com.rtitracker.data.model

enum class FilingMode(val displayName: String) {
    ONLINE("Online"),
    POST("Post"),
    HAND_DELIVERY("Hand Delivery");

    companion object {
        fun fromString(value: String): FilingMode {
            return entries.find { it.name == value } ?: ONLINE
        }
    }
}
```

### data/model/RTIApplication.kt
```kotlin
package com.rtitracker.data.model

import androidx.room.Entity
import androidx.room.PrimaryKey
import java.time.LocalDate

@Entity(tableName = "rti_applications")
data class RTIApplication(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val publicAuthority: String,
    val department: String,
    val pioName: String? = null,
    val pioDesignation: String? = null,
    val filingDate: LocalDate,
    val filingMode: FilingMode,
    val referenceNumber: String,
    val subject: String,
    val description: String,
    val isLifeLibertyCase: Boolean = false,
    val status: RTIStatus = RTIStatus.FILED,
    val pioResponseDate: LocalDate? = null,
    val pioResponseDeadline: LocalDate,
    val firstAppealDeadline: LocalDate? = null,
    val secondAppealDeadline: LocalDate? = null,
    val closedDate: LocalDate? = null,
    val notes: String? = null,
    val createdAt: LocalDate = LocalDate.now(),
    val updatedAt: LocalDate = LocalDate.now()
)
```

### data/model/Document.kt
```kotlin
package com.rtitracker.data.model

import androidx.room.Entity
import androidx.room.ForeignKey
import androidx.room.Index
import androidx.room.PrimaryKey
import java.time.LocalDate

enum class DocumentType(val displayName: String) {
    RTI_APPLICATION("RTI Application"),
    PIO_REPLY("PIO Reply"),
    FIRST_APPEAL("First Appeal"),
    FAA_ORDER("FAA Order"),
    SECOND_APPEAL("Second Appeal"),
    CIC_SIC_ORDER("CIC/SIC Order"),
    PAYMENT_RECEIPT("Payment Receipt"),
    OTHER("Other")
}

@Entity(
    tableName = "documents",
    foreignKeys = [
        ForeignKey(
            entity = RTIApplication::class,
            parentColumns = ["id"],
            childColumns = ["rtiId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["rtiId"])]
)
data class Document(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val rtiId: Long,
    val name: String,
    val filePath: String,
    val mimeType: String,
    val documentType: DocumentType,
    val fileSize: Long,
    val uploadDate: LocalDate = LocalDate.now(),
    val description: String? = null
)
```

### data/model/Appeal.kt
```kotlin
package com.rtitracker.data.model

import androidx.room.Entity
import androidx.room.ForeignKey
import androidx.room.Index
import androidx.room.PrimaryKey
import java.time.LocalDate

enum class AppealType(val displayName: String) {
    FIRST_APPEAL("First Appeal"),
    SECOND_APPEAL("Second Appeal")
}

enum class AppealStatus(val displayName: String) {
    FILED("Filed"),
    HEARING_SCHEDULED("Hearing Scheduled"),
    ORDER_RECEIVED("Order Received"),
    DISPOSED("Disposed")
}

@Entity(
    tableName = "appeals",
    foreignKeys = [
        ForeignKey(
            entity = RTIApplication::class,
            parentColumns = ["id"],
            childColumns = ["rtiId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["rtiId"])]
)
data class Appeal(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val rtiId: Long,
    val appealType: AppealType,
    val filingDate: LocalDate,
    val referenceNumber: String? = null,
    val grounds: String,
    val appealAuthority: String,
    val status: AppealStatus = AppealStatus.FILED,
    val hearingDate: LocalDate? = null,
    val orderDate: LocalDate? = null,
    val outcome: String? = null,
    val penaltyImposed: Boolean = false,
    val penaltyAmount: Double? = null,
    val notes: String? = null
)
```

### data/model/CICDirectory.kt
```kotlin
package com.rtitracker.data.model

data class CICDirectoryEntry(
    val state: String,
    val name: String,
    val address: String,
    val phone: String?,
    val email: String?,
    val website: String?,
    val isCentral: Boolean = false
)

object CICDirectory {
    val entries = listOf(
        CICDirectoryEntry(
            state = "Central",
            name = "Central Information Commission (CIC)",
            address = "Room No. 412, 'B' Wing, August Kranti Bhawan, Bhikaji Cama Place, New Delhi - 110066",
            phone = "011-26182583",
            email = "cic@nic.in",
            website = "https://cic.gov.in",
            isCentral = true
        ),
        CICDirectoryEntry(
            state = "Andhra Pradesh",
            name = "Andhra Pradesh State Information Commission",
            address = "D.No. 8-2-120/86/4, Road No. 2, Banjara Hills, Hyderabad - 500034",
            phone = "040-23545919",
            email = "apsic@ap.gov.in",
            website = "https://apsic.ap.gov.in"
        ),
        CICDirectoryEntry(
            state = "Bihar",
            name = "Bihar State Information Commission",
            address = "Biscomaun Bhawan, Gandhi Maidan, Patna - 800001",
            phone = "0612-2219012",
            email = "bsic-bih@nic.in",
            website = "https://bsic.bihar.gov.in"
        ),
        CICDirectoryEntry(
            state = "Delhi",
            name = "Delhi State Information Commission",
            address = "Old Secretariat, Delhi - 110054",
            phone = "011-23890185",
            email = "sic@delhi.gov.in",
            website = "https://dsic.delhi.gov.in"
        ),
        CICDirectoryEntry(
            state = "Gujarat",
            name = "Gujarat State Information Commission",
            address = "Block No. 19, 1st Floor, Udyog Bhavan, Gandhinagar - 382010",
            phone = "079-23252254",
            email = "gsic@gujarat.gov.in",
            website = "https://gsic.gujarat.gov.in"
        ),
        CICDirectoryEntry(
            state = "Karnataka",
            name = "Karnataka State Information Commission",
            address = "Room No. 557, 5th Floor, M.S. Building, Bengaluru - 560001",
            phone = "080-22353738",
            email = "ksic@karnataka.gov.in",
            website = "https://ksic.karnataka.gov.in"
        ),
        CICDirectoryEntry(
            state = "Kerala",
            name = "Kerala State Information Commission",
            address = "TC 9/1023, Pulimoodu Junction, Thiruvananthapuram - 695001",
            phone = "0471-2335199",
            email = "sic.kerala@gmail.com",
            website = "https://sic.kerala.gov.in"
        ),
        CICDirectoryEntry(
            state = "Madhya Pradesh",
            name = "Madhya Pradesh State Information Commission",
            address = "Tulsi Nagar, Bhopal - 462003",
            phone = "0755-2557856",
            email = "mpsic@nic.in",
            website = "https://mpsic.mp.gov.in"
        ),
        CICDirectoryEntry(
            state = "Maharashtra",
            name = "Maharashtra State Information Commission",
            address = "New Administrative Building, Opp. Mantralaya, Mumbai - 400032",
            phone = "022-22793411",
            email = "msic@maharashtra.gov.in",
            website = "https://msic.maharashtra.gov.in"
        ),
        CICDirectoryEntry(
            state = "Rajasthan",
            name = "Rajasthan State Information Commission",
            address = "Block-III, SSO Bhawan, Jaipur - 302005",
            phone = "0141-2227634",
            email = "rsic-rj@nic.in",
            website = "https://rsic.rajasthan.gov.in"
        ),
        CICDirectoryEntry(
            state = "Tamil Nadu",
            name = "Tamil Nadu State Information Commission",
            address = "No. 1, Anna Salai, Chennai - 600002",
            phone = "044-28520075",
            email = "tnsic@tn.gov.in",
            website = "https://tnsic.tn.gov.in"
        ),
        CICDirectoryEntry(
            state = "Telangana",
            name = "Telangana State Information Commission",
            address = "Gruhakalpa Complex, MJ Road, Hyderabad - 500001",
            phone = "040-23234565",
            email = "tsic@telangana.gov.in",
            website = "https://tsic.telangana.gov.in"
        ),
        CICDirectoryEntry(
            state = "Uttar Pradesh",
            name = "Uttar Pradesh State Information Commission",
            address = "8, Sarojini Naidu Marg, Lucknow - 226001",
            phone = "0522-2237173",
            email = "sic-up@nic.in",
            website = "https://sic.up.nic.in"
        ),
        CICDirectoryEntry(
            state = "West Bengal",
            name = "West Bengal State Information Commission",
            address = "Bhabani Bhawan, Alipore, Kolkata - 700027",
            phone = "033-24799848",
            email = "wbsic@wb.gov.in",
            website = "https://wbsic.gov.in"
        )
    )
}
```

### data/local/converters/Converters.kt
```kotlin
package com.rtitracker.data.local.converters

import androidx.room.TypeConverter
import com.rtitracker.data.model.*
import java.time.LocalDate

class Converters {
    @TypeConverter
    fun fromLocalDate(date: LocalDate?): String? = date?.toString()

    @TypeConverter
    fun toLocalDate(dateString: String?): LocalDate? = dateString?.let { LocalDate.parse(it) }

    @TypeConverter
    fun fromRTIStatus(status: RTIStatus): String = status.name

    @TypeConverter
    fun toRTIStatus(statusString: String): RTIStatus = RTIStatus.fromString(statusString)

    @TypeConverter
    fun fromFilingMode(mode: FilingMode): String = mode.name

    @TypeConverter
    fun toFilingMode(modeString: String): FilingMode = FilingMode.fromString(modeString)

    @TypeConverter
    fun fromDocumentType(type: DocumentType): String = type.name

    @TypeConverter
    fun toDocumentType(typeString: String): DocumentType = 
        DocumentType.entries.find { it.name == typeString } ?: DocumentType.OTHER

    @TypeConverter
    fun fromAppealType(type: AppealType): String = type.name

    @TypeConverter
    fun toAppealType(typeString: String): AppealType = 
        AppealType.entries.find { it.name == typeString } ?: AppealType.FIRST_APPEAL

    @TypeConverter
    fun fromAppealStatus(status: AppealStatus): String = status.name

    @TypeConverter
    fun toAppealStatus(statusString: String): AppealStatus = 
        AppealStatus.entries.find { it.name == statusString } ?: AppealStatus.FILED
}
```

### data/local/dao/RTIDao.kt
```kotlin
package com.rtitracker.data.local.dao

import androidx.room.*
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.model.RTIStatus
import kotlinx.coroutines.flow.Flow
import java.time.LocalDate

@Dao
interface RTIDao {
    @Query("SELECT * FROM rti_applications ORDER BY filingDate DESC")
    fun getAllRTIs(): Flow<List<RTIApplication>>

    @Query("SELECT * FROM rti_applications WHERE id = :id")
    fun getRTIById(id: Long): Flow<RTIApplication?>

    @Query("SELECT * FROM rti_applications WHERE id = :id")
    suspend fun getRTIByIdSync(id: Long): RTIApplication?

    @Query("SELECT * FROM rti_applications WHERE status = :status ORDER BY filingDate DESC")
    fun getRTIsByStatus(status: RTIStatus): Flow<List<RTIApplication>>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE status NOT IN ('CLOSED', 'REPLY_RECEIVED', 'FAA_ORDER_RECEIVED') 
        AND pioResponseDeadline < :currentDate
        ORDER BY pioResponseDeadline ASC
    """)
    fun getOverdueRTIs(currentDate: LocalDate = LocalDate.now()): Flow<List<RTIApplication>>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE status IN ('FIRST_APPEAL_FILED', 'SECOND_APPEAL_FILED')
        ORDER BY filingDate DESC
    """)
    fun getRTIsUnderAppeal(): Flow<List<RTIApplication>>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE status NOT IN ('CLOSED', 'REPLY_RECEIVED', 'FAA_ORDER_RECEIVED')
        ORDER BY pioResponseDeadline ASC
    """)
    fun getPendingRTIs(): Flow<List<RTIApplication>>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE publicAuthority LIKE '%' || :query || '%'
        OR subject LIKE '%' || :query || '%'
        OR referenceNumber LIKE '%' || :query || '%'
        OR description LIKE '%' || :query || '%'
        ORDER BY filingDate DESC
    """)
    fun searchRTIs(query: String): Flow<List<RTIApplication>>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE strftime('%Y', filingDate) = :year
        ORDER BY filingDate DESC
    """)
    fun getRTIsByYear(year: String): Flow<List<RTIApplication>>

    @Query("SELECT COUNT(*) FROM rti_applications")
    fun getTotalCount(): Flow<Int>

    @Query("""
        SELECT COUNT(*) FROM rti_applications 
        WHERE status NOT IN ('CLOSED', 'REPLY_RECEIVED', 'FAA_ORDER_RECEIVED')
    """)
    fun getPendingCount(): Flow<Int>

    @Query("""
        SELECT COUNT(*) FROM rti_applications 
        WHERE status NOT IN ('CLOSED', 'REPLY_RECEIVED', 'FAA_ORDER_RECEIVED') 
        AND pioResponseDeadline < :currentDate
    """)
    fun getOverdueCount(currentDate: LocalDate = LocalDate.now()): Flow<Int>

    @Query("""
        SELECT COUNT(*) FROM rti_applications 
        WHERE status IN ('FIRST_APPEAL_FILED', 'SECOND_APPEAL_FILED')
    """)
    fun getUnderAppealCount(): Flow<Int>

    @Query("SELECT DISTINCT strftime('%Y', filingDate) as year FROM rti_applications ORDER BY year DESC")
    fun getDistinctYears(): Flow<List<String>>

    @Query("SELECT DISTINCT publicAuthority FROM rti_applications ORDER BY publicAuthority")
    fun getDistinctAuthorities(): Flow<List<String>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertRTI(rti: RTIApplication): Long

    @Update
    suspend fun updateRTI(rti: RTIApplication)

    @Delete
    suspend fun deleteRTI(rti: RTIApplication)

    @Query("DELETE FROM rti_applications WHERE id = :id")
    suspend fun deleteRTIById(id: Long)

    @Query("""
        SELECT * FROM rti_applications 
        WHERE pioResponseDeadline BETWEEN :startDate AND :endDate
        AND status NOT IN ('CLOSED', 'REPLY_RECEIVED', 'FAA_ORDER_RECEIVED')
    """)
    suspend fun getRTIsWithUpcomingDeadlines(startDate: LocalDate, endDate: LocalDate): List<RTIApplication>

    @Query("""
        SELECT * FROM rti_applications 
        WHERE firstAppealDeadline BETWEEN :startDate AND :endDate
        AND status = 'NO_REPLY'
    """)
    suspend fun getRTIsWithUpcomingAppealDeadlines(startDate: LocalDate, endDate: LocalDate): List<RTIApplication>
}
```

### data/local/dao/DocumentDao.kt
```kotlin
package com.rtitracker.data.local.dao

import androidx.room.*
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.DocumentType
import kotlinx.coroutines.flow.Flow

@Dao
interface DocumentDao {
    @Query("SELECT * FROM documents WHERE rtiId = :rtiId ORDER BY uploadDate DESC")
    fun getDocumentsByRTI(rtiId: Long): Flow<List<Document>>

    @Query("SELECT * FROM documents WHERE id = :id")
    suspend fun getDocumentById(id: Long): Document?

    @Query("SELECT * FROM documents WHERE rtiId = :rtiId AND documentType = :type")
    fun getDocumentsByType(rtiId: Long, type: DocumentType): Flow<List<Document>>

    @Query("SELECT * FROM documents ORDER BY uploadDate DESC")
    fun getAllDocuments(): Flow<List<Document>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertDocument(document: Document): Long

    @Update
    suspend fun updateDocument(document: Document)

    @Delete
    suspend fun deleteDocument(document: Document)

    @Query("DELETE FROM documents WHERE id = :id")
    suspend fun deleteDocumentById(id: Long)

    @Query("DELETE FROM documents WHERE rtiId = :rtiId")
    suspend fun deleteDocumentsByRTI(rtiId: Long)
}
```

### data/local/dao/AppealDao.kt
```kotlin
package com.rtitracker.data.local.dao

import androidx.room.*
import com.rtitracker.data.model.Appeal
import com.rtitracker.data.model.AppealType
import kotlinx.coroutines.flow.Flow

@Dao
interface AppealDao {
    @Query("SELECT * FROM appeals WHERE rtiId = :rtiId ORDER BY filingDate DESC")
    fun getAppealsByRTI(rtiId: Long): Flow<List<Appeal>>

    @Query("SELECT * FROM appeals WHERE id = :id")
    suspend fun getAppealById(id: Long): Appeal?

    @Query("SELECT * FROM appeals WHERE rtiId = :rtiId AND appealType = :type")
    fun getAppealByType(rtiId: Long, type: AppealType): Flow<Appeal?>

    @Query("SELECT * FROM appeals ORDER BY filingDate DESC")
    fun getAllAppeals(): Flow<List<Appeal>>

    @Query("""
        SELECT * FROM appeals 
        WHERE status NOT IN ('ORDER_RECEIVED', 'DISPOSED')
        ORDER BY filingDate DESC
    """)
    fun getPendingAppeals(): Flow<List<Appeal>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAppeal(appeal: Appeal): Long

    @Update
    suspend fun updateAppeal(appeal: Appeal)

    @Delete
    suspend fun deleteAppeal(appeal: Appeal)

    @Query("DELETE FROM appeals WHERE id = :id")
    suspend fun deleteAppealById(id: Long)

    @Query("DELETE FROM appeals WHERE rtiId = :rtiId")
    suspend fun deleteAppealsByRTI(rtiId: Long)
}
```

### data/local/RTIDatabase.kt
```kotlin
package com.rtitracker.data.local

import androidx.room.Database
import androidx.room.RoomDatabase
import androidx.room.TypeConverters
import com.rtitracker.data.local.converters.Converters
import com.rtitracker.data.local.dao.AppealDao
import com.rtitracker.data.local.dao.DocumentDao
import com.rtitracker.data.local.dao.RTIDao
import com.rtitracker.data.model.Appeal
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.RTIApplication

@Database(
    entities = [RTIApplication::class, Document::class, Appeal::class],
    version = 1,
    exportSchema = true
)
@TypeConverters(Converters::class)
abstract class RTIDatabase : RoomDatabase() {
    abstract fun rtiDao(): RTIDao
    abstract fun documentDao(): DocumentDao
    abstract fun appealDao(): AppealDao
}
```

### data/repository/RTIRepository.kt
```kotlin
package com.rtitracker.data.repository

import com.rtitracker.data.local.dao.AppealDao
import com.rtitracker.data.local.dao.DocumentDao
import com.rtitracker.data.local.dao.RTIDao
import com.rtitracker.data.model.*
import kotlinx.coroutines.flow.Flow
import java.time.LocalDate
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class RTIRepository @Inject constructor(
    private val rtiDao: RTIDao,
    private val documentDao: DocumentDao,
    private val appealDao: AppealDao
) {
    // RTI Operations
    fun getAllRTIs(): Flow<List<RTIApplication>> = rtiDao.getAllRTIs()
    
    fun getRTIById(id: Long): Flow<RTIApplication?> = rtiDao.getRTIById(id)
    
    suspend fun getRTIByIdSync(id: Long): RTIApplication? = rtiDao.getRTIByIdSync(id)
    
    fun getRTIsByStatus(status: RTIStatus): Flow<List<RTIApplication>> = 
        rtiDao.getRTIsByStatus(status)
    
    fun getOverdueRTIs(): Flow<List<RTIApplication>> = rtiDao.getOverdueRTIs()
    
    fun getRTIsUnderAppeal(): Flow<List<RTIApplication>> = rtiDao.getRTIsUnderAppeal()
    
    fun getPendingRTIs(): Flow<List<RTIApplication>> = rtiDao.getPendingRTIs()
    
    fun searchRTIs(query: String): Flow<List<RTIApplication>> = rtiDao.searchRTIs(query)
    
    fun getRTIsByYear(year: String): Flow<List<RTIApplication>> = rtiDao.getRTIsByYear(year)
    
    fun getTotalCount(): Flow<Int> = rtiDao.getTotalCount()
    
    fun getPendingCount(): Flow<Int> = rtiDao.getPendingCount()
    
    fun getOverdueCount(): Flow<Int> = rtiDao.getOverdueCount()
    
    fun getUnderAppealCount(): Flow<Int> = rtiDao.getUnderAppealCount()
    
    fun getDistinctYears(): Flow<List<String>> = rtiDao.getDistinctYears()
    
    fun getDistinctAuthorities(): Flow<List<String>> = rtiDao.getDistinctAuthorities()
    
    suspend fun insertRTI(rti: RTIApplication): Long = rtiDao.insertRTI(rti)
    
    suspend fun updateRTI(rti: RTIApplication) = rtiDao.updateRTI(rti)
    
    suspend fun deleteRTI(rti: RTIApplication) = rtiDao.deleteRTI(rti)
    
    suspend fun deleteRTIById(id: Long) = rtiDao.deleteRTIById(id)
    
    suspend fun getRTIsWithUpcomingDeadlines(startDate: LocalDate, endDate: LocalDate): List<RTIApplication> =
        rtiDao.getRTIsWithUpcomingDeadlines(startDate, endDate)
    
    suspend fun getRTIsWithUpcomingAppealDeadlines(startDate: LocalDate, endDate: LocalDate): List<RTIApplication> =
        rtiDao.getRTIsWithUpcomingAppealDeadlines(startDate, endDate)

    // Document Operations
    fun getDocumentsByRTI(rtiId: Long): Flow<List<Document>> = documentDao.getDocumentsByRTI(rtiId)
    
    suspend fun getDocumentById(id: Long): Document? = documentDao.getDocumentById(id)
    
    fun getDocumentsByType(rtiId: Long, type: DocumentType): Flow<List<Document>> =
        documentDao.getDocumentsByType(rtiId, type)
    
    fun getAllDocuments(): Flow<List<Document>> = documentDao.getAllDocuments()
    
    suspend fun insertDocument(document: Document): Long = documentDao.insertDocument(document)
    
    suspend fun updateDocument(document: Document) = documentDao.updateDocument(document)
    
    suspend fun deleteDocument(document: Document) = documentDao.deleteDocument(document)
    
    suspend fun deleteDocumentById(id: Long) = documentDao.deleteDocumentById(id)

    // Appeal Operations
    fun getAppealsByRTI(rtiId: Long): Flow<List<Appeal>> = appealDao.getAppealsByRTI(rtiId)
    
    suspend fun getAppealById(id: Long): Appeal? = appealDao.getAppealById(id)
    
    fun getAppealByType(rtiId: Long, type: AppealType): Flow<Appeal?> =
        appealDao.getAppealByType(rtiId, type)
    
    fun getAllAppeals(): Flow<List<Appeal>> = appealDao.getAllAppeals()
    
    fun getPendingAppeals(): Flow<List<Appeal>> = appealDao.getPendingAppeals()
    
    suspend fun insertAppeal(appeal: Appeal): Long = appealDao.insertAppeal(appeal)
    
    suspend fun updateAppeal(appeal: Appeal) = appealDao.updateAppeal(appeal)
    
    suspend fun deleteAppeal(appeal: Appeal) = appealDao.deleteAppeal(appeal)
}
```

### data/preferences/PreferencesManager.kt
```kotlin
package com.rtitracker.data.preferences

import android.content.Context
import androidx.datastore.core.DataStore
import androidx.datastore.preferences.core.*
import androidx.datastore.preferences.preferencesDataStore
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.map
import java.io.IOException
import javax.inject.Inject
import javax.inject.Singleton

private val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "rti_preferences")

@Singleton
class PreferencesManager @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val dataStore = context.dataStore

    val notificationsEnabled: Flow<Boolean> = dataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences ->
            preferences[NOTIFICATIONS_ENABLED] ?: true
        }

    val reminderDaysBefore: Flow<Int> = dataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences ->
            preferences[REMINDER_DAYS_BEFORE] ?: 3
        }

    val darkModeEnabled: Flow<Boolean> = dataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences ->
            preferences[DARK_MODE_ENABLED] ?: false
        }

    val cloudBackupEnabled: Flow<Boolean> = dataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences ->
            preferences[CLOUD_BACKUP_ENABLED] ?: false
        }

    val defaultFilingMode: Flow<String> = dataStore.data
        .catch { exception ->
            if (exception is IOException) {
                emit(emptyPreferences())
            } else {
                throw exception
            }
        }
        .map { preferences ->
            preferences[DEFAULT_FILING_MODE] ?: "ONLINE"
        }

    suspend fun setNotificationsEnabled(enabled: Boolean) {
        dataStore.edit { preferences ->
            preferences[NOTIFICATIONS_ENABLED] = enabled
        }
    }

    suspend fun setReminderDaysBefore(days: Int) {
        dataStore.edit { preferences ->
            preferences[REMINDER_DAYS_BEFORE] = days
        }
    }

    suspend fun setDarkModeEnabled(enabled: Boolean) {
        dataStore.edit { preferences ->
            preferences[DARK_MODE_ENABLED] = enabled
        }
    }

    suspend fun setCloudBackupEnabled(enabled: Boolean) {
        dataStore.edit { preferences ->
            preferences[CLOUD_BACKUP_ENABLED] = enabled
        }
    }

    suspend fun setDefaultFilingMode(mode: String) {
        dataStore.edit { preferences ->
            preferences[DEFAULT_FILING_MODE] = mode
        }
    }

    companion object {
        private val NOTIFICATIONS_ENABLED = booleanPreferencesKey("notifications_enabled")
        private val REMINDER_DAYS_BEFORE = intPreferencesKey("reminder_days_before")
        private val DARK_MODE_ENABLED = booleanPreferencesKey("dark_mode_enabled")
        private val CLOUD_BACKUP_ENABLED = booleanPreferencesKey("cloud_backup_enabled")
        private val DEFAULT_FILING_MODE = stringPreferencesKey("default_filing_mode")
    }
}
```

### domain/util/RTIActConstants.kt
```kotlin
package com.rtitracker.domain.util

/**
 * Constants based on the Right to Information Act, 2005 (India)
 * All timelines are legally accurate as per the Act
 */
object RTIActConstants {
    // Section 7(1) - Time limit for disposal of request
    const val PIO_RESPONSE_DAYS = 30
    
    // Section 7(1) - For matters concerning life or liberty
    const val LIFE_LIBERTY_RESPONSE_HOURS = 48
    
    // Section 19(1) - First Appeal timeline
    const val FIRST_APPEAL_DAYS = 30
    
    // Section 19(3) - Second Appeal timeline
    const val SECOND_APPEAL_DAYS = 90
    
    // Section 7(3)(a) - Extension period
    const val EXTENSION_DAYS = 15
    
    // Section 19(6) - Appeal disposal time by First Appellate Authority
    const val FAA_DISPOSAL_DAYS = 30
    
    // Extension for FAA in exceptional cases
    const val FAA_EXTENSION_DAYS = 15
    
    // Section 20 - Penalty
    const val PENALTY_PER_DAY = 250.0
    const val MAX_PENALTY = 25000.0
    
    // Transfer related
    const val TRANSFER_DAYS = 5
    
    // Section 4(1)(b) - Suo motu disclosure update frequency
    const val SUO_MOTU_UPDATE_DAYS = 120
}
```

### domain/util/DateCalculator.kt
```kotlin
package com.rtitracker.domain.util

import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.model.RTIStatus
import java.time.DayOfWeek
import java.time.LocalDate
import java.time.LocalDateTime
import java.time.temporal.ChronoUnit

/**
 * Calculates all RTI-related deadlines as per RTI Act, 2005
 */
object DateCalculator {
    
    /**
     * Calculate PIO response deadline
     * Section 7(1): 30 days for normal cases
     * Section 7(1): 48 hours for life & liberty cases
     */
    fun calculatePIOResponseDeadline(filingDate: LocalDate, isLifeLibertyCase: Boolean): LocalDate {
        return if (isLifeLibertyCase) {
            // 48 hours = 2 days
            addWorkingDays(filingDate, 2)
        } else {
            addWorkingDays(filingDate, RTIActConstants.PIO_RESPONSE_DAYS)
        }
    }
    
    /**
     * Calculate First Appeal deadline
     * Section 19(1): Within 30 days from the date on which the decision should have been made
     * or was actually received
     */
    fun calculateFirstAppealDeadline(
        pioResponseDeadline: LocalDate,
        pioResponseDate: LocalDate? = null
    ): LocalDate {
        val baseDate = pioResponseDate ?: pioResponseDeadline
        return addWorkingDays(baseDate, RTIActConstants.FIRST_APPEAL_DAYS)
    }
    
    /**
     * Calculate Second Appeal deadline
     * Section 19(3): Within 90 days from the date on which the decision should have been made
     * by FAA or was actually received
     */
    fun calculateSecondAppealDeadline(
        faaOrderDate: LocalDate? = null,
        firstAppealDate: LocalDate
    ): LocalDate {
        val faaDeadline = addWorkingDays(firstAppealDate, RTIActConstants.FAA_DISPOSAL_DAYS)
        val baseDate = faaOrderDate ?: faaDeadline
        return addWorkingDays(baseDate, RTIActConstants.SECOND_APPEAL_DAYS)
    }
    
    /**
     * Calculate days remaining until deadline
     */
    fun getDaysRemaining(deadline: LocalDate): Long {
        return ChronoUnit.DAYS.between(LocalDate.now(), deadline)
    }
    
    /**
     * Calculate hours remaining (for life & liberty cases)
     */
    fun getHoursRemaining(deadline: LocalDateTime): Long {
        return ChronoUnit.HOURS.between(LocalDateTime.now(), deadline)
    }
    
    /**
     * Check if deadline is overdue
     */
    fun isOverdue(deadline: LocalDate): Boolean {
        return LocalDate.now().isAfter(deadline)
    }
    
    /**
     * Calculate days overdue
     */
    fun getDaysOverdue(deadline: LocalDate): Long {
        return if (isOverdue(deadline)) {
            ChronoUnit.DAYS.between(deadline, LocalDate.now())
        } else {
            0
        }
    }
    
    /**
     * Calculate potential penalty amount
     * Section 20: Rs. 250 per day, max Rs. 25,000
     */
    fun calculatePenalty(deadline: LocalDate): Double {
        val daysOverdue = getDaysOverdue(deadline)
        val penalty = daysOverdue * RTIActConstants.PENALTY_PER_DAY
        return minOf(penalty, RTIActConstants.MAX_PENALTY)
    }
    
    /**
     * Add working days (excluding Sundays and public holidays)
     * Note: This is a simplified version. In production, you'd want to
     * include a proper holiday calendar
     */
    private fun addWorkingDays(date: LocalDate, days: Int): LocalDate {
        var result = date
        var addedDays = 0
        
        while (addedDays < days) {
            result = result.plusDays(1)
            // Skip Sundays (second and fourth Saturdays are holidays in govt offices,
            // but for simplicity, we only skip Sundays here)
            if (result.dayOfWeek != DayOfWeek.SUNDAY) {
                addedDays++
            }
        }
        
        return result
    }
    
    /**
     * Get deadline status for display
     */
    fun getDeadlineStatus(deadline: LocalDate): DeadlineStatus {
        val daysRemaining = getDaysRemaining(deadline)
        
        return when {
            daysRemaining < 0 -> DeadlineStatus.OVERDUE
            daysRemaining <= 3 -> DeadlineStatus.CRITICAL
            daysRemaining <= 7 -> DeadlineStatus.WARNING
            else -> DeadlineStatus.NORMAL
        }
    }
    
    /**
     * Calculate all deadlines for an RTI application
     */
    fun calculateAllDeadlines(
        filingDate: LocalDate,
        isLifeLibertyCase: Boolean
    ): RTIDeadlines {
        val pioDeadline = calculatePIOResponseDeadline(filingDate, isLifeLibertyCase)
        val firstAppealDeadline = calculateFirstAppealDeadline(pioDeadline)
        
        return RTIDeadlines(
            pioResponseDeadline = pioDeadline,
            firstAppealDeadline = firstAppealDeadline,
            isLifeLibertyCase = isLifeLibertyCase
        )
    }
    
    /**
     * Update deadlines based on current status
     */
    fun updateDeadlinesForStatus(
        rti: RTIApplication,
        newStatus: RTIStatus,
        responseDate: LocalDate? = null
    ): RTIApplication {
        return when (newStatus) {
            RTIStatus.REPLY_RECEIVED, RTIStatus.NO_REPLY -> {
                val firstAppealDeadline = calculateFirstAppealDeadline(
                    rti.pioResponseDeadline,
                    responseDate
                )
                rti.copy(
                    status = newStatus,
                    pioResponseDate = responseDate,
                    firstAppealDeadline = firstAppealDeadline
                )
            }
            RTIStatus.FIRST_APPEAL_FILED -> {
                rti.copy(status = newStatus)
            }
            RTIStatus.FAA_ORDER_RECEIVED -> {
                val secondAppealDeadline = calculateSecondAppealDeadline(
                    responseDate,
                    rti.firstAppealDeadline ?: LocalDate.now()
                )
                rti.copy(
                    status = newStatus,
                    secondAppealDeadline = secondAppealDeadline
                )
            }
            else -> rti.copy(status = newStatus)
        }
    }
}

enum class DeadlineStatus {
    NORMAL,
    WARNING,
    CRITICAL,
    OVERDUE
}

data class RTIDeadlines(
    val pioResponseDeadline: LocalDate,
    val firstAppealDeadline: LocalDate,
    val secondAppealDeadline: LocalDate? = null,
    val isLifeLibertyCase: Boolean = false
)
```

### domain/usecase/CalculateDeadlinesUseCase.kt
```kotlin
package com.rtitracker.domain.usecase

import com.rtitracker.data.model.RTIApplication
import com.rtitracker.domain.util.DateCalculator
import com.rtitracker.domain.util.DeadlineStatus
import java.time.LocalDate
import javax.inject.Inject

data class DeadlineInfo(
    val deadline: LocalDate,
    val daysRemaining: Long,
    val status: DeadlineStatus,
    val isOverdue: Boolean,
    val potentialPenalty: Double
)

data class RTIDeadlineInfo(
    val rti: RTIApplication,
    val pioDeadlineInfo: DeadlineInfo,
    val firstAppealDeadlineInfo: DeadlineInfo?,
    val secondAppealDeadlineInfo: DeadlineInfo?
)

class CalculateDeadlinesUseCase @Inject constructor() {
    
    operator fun invoke(rti: RTIApplication): RTIDeadlineInfo {
        val pioDeadlineInfo = calculateDeadlineInfo(rti.pioResponseDeadline)
        
        val firstAppealDeadlineInfo = rti.firstAppealDeadline?.let {
            calculateDeadlineInfo(it)
        }
        
        val secondAppealDeadlineInfo = rti.secondAppealDeadline?.let {
            calculateDeadlineInfo(it)
        }
        
        return RTIDeadlineInfo(
            rti = rti,
            pioDeadlineInfo = pioDeadlineInfo,
            firstAppealDeadlineInfo = firstAppealDeadlineInfo,
            secondAppealDeadlineInfo = secondAppealDeadlineInfo
        )
    }
    
    private fun calculateDeadlineInfo(deadline: LocalDate): DeadlineInfo {
        val daysRemaining = DateCalculator.getDaysRemaining(deadline)
        val status = DateCalculator.getDeadlineStatus(deadline)
        val isOverdue = DateCalculator.isOverdue(deadline)
        val penalty = DateCalculator.calculatePenalty(deadline)
        
        return DeadlineInfo(
            deadline = deadline,
            daysRemaining = daysRemaining,
            status = status,
            isOverdue = isOverdue,
            potentialPenalty = penalty
        )
    }
}
```

### domain/usecase/GetDashboardStatsUseCase.kt
```kotlin
package com.rtitracker.domain.usecase

import com.rtitracker.data.repository.RTIRepository
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.combine
import javax.inject.Inject

data class DashboardStats(
    val totalRTIs: Int,
    val pendingResponses: Int,
    val overdueRTIs: Int,
    val underAppeal: Int
)

class GetDashboardStatsUseCase @Inject constructor(
    private val repository: RTIRepository
) {
    operator fun invoke(): Flow<DashboardStats> {
        return combine(
            repository.getTotalCount(),
            repository.getPendingCount(),
            repository.getOverdueCount(),
            repository.getUnderAppealCount()
        ) { total, pending, overdue, appeal ->
            DashboardStats(
                totalRTIs = total,
                pendingResponses = pending,
                overdueRTIs = overdue,
                underAppeal = appeal
            )
        }
    }
}
```

### domain/usecase/ExportRTIUseCase.kt
```kotlin
package com.rtitracker.domain.usecase

import android.content.Context
import com.rtitracker.data.model.Appeal
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.repository.RTIRepository
import com.rtitracker.domain.util.DateCalculator
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.withContext
import java.io.File
import java.io.FileOutputStream
import java.time.format.DateTimeFormatter
import javax.inject.Inject

class ExportRTIUseCase @Inject constructor(
    @ApplicationContext private val context: Context,
    private val repository: RTIRepository
) {
    private val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")
    
    suspend fun exportToPdf(rtiId: Long): Result<File> = withContext(Dispatchers.IO) {
        try {
            val rti = repository.getRTIByIdSync(rtiId)
                ?: return@withContext Result.failure(Exception("RTI not found"))
            
            val documents = repository.getDocumentsByRTI(rtiId).first()
            val appeals = repository.getAppealsByRTI(rtiId).first()
            
            val content = buildReportContent(rti, documents, appeals)
            val file = createTextFile(rti.referenceNumber, content)
            
            Result.success(file)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    private fun buildReportContent(
        rti: RTIApplication,
        documents: List<Document>,
        appeals: List<Appeal>
    ): String {
        return buildString {
            appendLine("=" .repeat(60))
            appendLine("RTI APPLICATION REPORT")
            appendLine("=".repeat(60))
            appendLine()
            
            // Basic Information
            appendLine("BASIC INFORMATION")
            appendLine("-".repeat(40))
            appendLine("Reference Number: ${rti.referenceNumber}")
            appendLine("Public Authority: ${rti.publicAuthority}")
            appendLine("Department: ${rti.department}")
            rti.pioName?.let { appendLine("PIO Name: $it") }
            rti.pioDesignation?.let { appendLine("PIO Designation: $it") }
            appendLine("Filing Date: ${rti.filingDate.format(dateFormatter)}")
            appendLine("Filing Mode: ${rti.filingMode.displayName}")
            appendLine("Status: ${rti.status.displayName}")
            if (rti.isLifeLibertyCase) {
                appendLine("Case Type: Life & Liberty (48 hours deadline)")
            }
            appendLine()
            
            // Subject and Description
            appendLine("SUBJECT & DESCRIPTION")
            appendLine("-".repeat(40))
            appendLine("Subject: ${rti.subject}")
            appendLine()
            appendLine("Description:")
            appendLine(rti.description)
            appendLine()
            
            // Deadlines
            appendLine("DEADLINES & TIMELINE")
            appendLine("-".repeat(40))
            appendLine("PIO Response Deadline: ${rti.pioResponseDeadline.format(dateFormatter)}")
            
            val daysRemaining = DateCalculator.getDaysRemaining(rti.pioResponseDeadline)
            if (daysRemaining < 0) {
                appendLine("Status: OVERDUE by ${-daysRemaining} days")
                val penalty = DateCalculator.calculatePenalty(rti.pioResponseDeadline)
                appendLine("Potential Penalty: Rs. ${String.format("%.2f", penalty)}")
            } else {
                appendLine("Days Remaining: $daysRemaining")
            }
            
            rti.pioResponseDate?.let {
                appendLine("Response Received: ${it.format(dateFormatter)}")
            }
            
            rti.firstAppealDeadline?.let {
                appendLine("First Appeal Deadline: ${it.format(dateFormatter)}")
            }
            
            rti.secondAppealDeadline?.let {
                appendLine("Second Appeal Deadline: ${it.format(dateFormatter)}")
            }
            appendLine()
            
            // Appeals
            if (appeals.isNotEmpty()) {
                appendLine("APPEALS")
                appendLine("-".repeat(40))
                appeals.forEach { appeal ->
                    appendLine()
                    appendLine("${appeal.appealType.displayName}")
                    appendLine("  Filing Date: ${appeal.filingDate.format(dateFormatter)}")
                    appeal.referenceNumber?.let { appendLine("  Reference: $it") }
                    appendLine("  Authority: ${appeal.appealAuthority}")
                    appendLine("  Status: ${appeal.status.displayName}")
                    appendLine("  Grounds: ${appeal.grounds}")
                    appeal.hearingDate?.let { 
                        appendLine("  Hearing Date: ${it.format(dateFormatter)}") 
                    }
                    appeal.orderDate?.let { 
                        appendLine("  Order Date: ${it.format(dateFormatter)}") 
                    }
                    appeal.outcome?.let { appendLine("  Outcome: $it") }
                    if (appeal.penaltyImposed) {
                        appendLine("  Penalty Imposed: Yes")
                        appeal.penaltyAmount?.let { 
                            appendLine("  Penalty Amount: Rs. ${String.format("%.2f", it)}") 
                        }
                    }
                }
                appendLine()
            }
            
            // Documents
            if (documents.isNotEmpty()) {
                appendLine("ATTACHED DOCUMENTS")
                appendLine("-".repeat(40))
                documents.forEach { doc ->
                    appendLine("- ${doc.name} (${doc.documentType.displayName})")
                    appendLine("  Uploaded: ${doc.uploadDate.format(dateFormatter)}")
                    doc.description?.let { appendLine("  Description: $it") }
                }
                appendLine()
            }
            
            // Notes
            rti.notes?.let {
                appendLine("NOTES")
                appendLine("-".repeat(40))
                appendLine(it)
                appendLine()
            }
            
            appendLine("=".repeat(60))
            appendLine("Report Generated on: ${java.time.LocalDateTime.now()}")
            appendLine("Generated by RTI Tracker App")
            appendLine("=".repeat(60))
        }
    }
    
    private fun createTextFile(referenceNumber: String, content: String): File {
        val fileName = "RTI_${referenceNumber.replace("/", "_")}_Report.txt"
        val file = File(context.cacheDir, fileName)
        
        FileOutputStream(file).use { fos ->
            fos.write(content.toByteArray())
        }
        
        return file
    }
}
```

### di/AppModule.kt
```kotlin
package com.rtitracker.di

import android.content.Context
import androidx.room.Room
import com.rtitracker.data.local.RTIDatabase
import com.rtitracker.data.local.dao.AppealDao
import com.rtitracker.data.local.dao.DocumentDao
import com.rtitracker.data.local.dao.RTIDao
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun provideRTIDatabase(
        @ApplicationContext context: Context
    ): RTIDatabase {
        return Room.databaseBuilder(
            context,
            RTIDatabase::class.java,
            "rti_database"
        )
            .fallbackToDestructiveMigration()
            .build()
    }

    @Provides
    @Singleton
    fun provideRTIDao(database: RTIDatabase): RTIDao {
        return database.rtiDao()
    }

    @Provides
    @Singleton
    fun provideDocumentDao(database: RTIDatabase): DocumentDao {
        return database.documentDao()
    }

    @Provides
    @Singleton
    fun provideAppealDao(database: RTIDatabase): AppealDao {
        return database.appealDao()
    }
}
```

### ui/theme/Color.kt
```kotlin
package com.rtitracker.ui.theme

import androidx.compose.ui.graphics.Color

// Primary colors
val Primary = Color(0xFF1565C0)
val PrimaryVariant = Color(0xFF0D47A1)
val PrimaryLight = Color(0xFF5E92F3)

// Secondary colors
val Secondary = Color(0xFFFF6F00)
val SecondaryVariant = Color(0xFFC43E00)
val SecondaryLight = Color(0xFFFFA040)

// Background colors
val Background = Color(0xFFFAFAFA)
val Surface = Color(0xFFFFFFFF)
val SurfaceVariant = Color(0xFFF5F5F5)

// Status colors
val Success = Color(0xFF388E3C)
val SuccessLight = Color(0xFFE8F5E9)
val Warning = Color(0xFFF57C00)
val WarningLight = Color(0xFFFFF3E0)
val Error = Color(0xFFD32F2F)
val ErrorLight = Color(0xFFFFEBEE)
val Info = Color(0xFF1976D2)
val InfoLight = Color(0xFFE3F2FD)

// Text colors
val OnPrimary = Color(0xFFFFFFFF)
val OnSecondary = Color(0xFFFFFFFF)
val OnBackground = Color(0xFF212121)
val OnSurface = Color(0xFF212121)
val OnSurfaceVariant = Color(0xFF757575)

// Status badge colors
val StatusFiled = Color(0xFF1976D2)
val StatusReplyReceived = Color(0xFF388E3C)
val StatusNoReply = Color(0xFFD32F2F)
val StatusFirstAppeal = Color(0xFFF57C00)
val StatusFAAOrder = Color(0xFF7B1FA2)
val StatusSecondAppeal = Color(0xFF00796B)
val StatusClosed = Color(0xFF616161)

// Dark theme colors
val PrimaryDark = Color(0xFF90CAF9)
val SecondaryDark = Color(0xFFFFB74D)
val BackgroundDark = Color(0xFF121212)
val SurfaceDark = Color(0xFF1E1E1E)
val OnPrimaryDark = Color(0xFF000000)
val OnSecondaryDark = Color(0xFF000000)
val OnBackgroundDark = Color(0xFFE0E0E0)
val OnSurfaceDark = Color(0xFFE0E0E0)
```

### ui/theme/Type.kt
```kotlin
package com.rtitracker.ui.theme

import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp

val Typography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp
    ),
    displayMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 45.sp,
        lineHeight = 52.sp,
        letterSpacing = 0.sp
    ),
    displaySmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 36.sp,
        lineHeight = 44.sp,
        letterSpacing = 0.sp
    ),
    headlineLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 32.sp,
        lineHeight = 40.sp,
        letterSpacing = 0.sp
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 28.sp,
        lineHeight = 36.sp,
        letterSpacing = 0.sp
    ),
    headlineSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 24.sp,
        lineHeight = 32.sp,
        letterSpacing = 0.sp
    ),
    titleLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 22.sp,
        lineHeight = 28.sp,
        letterSpacing = 0.sp
    ),
    titleMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.15.sp
    ),
    titleSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.25.sp
    ),
    bodySmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.4.sp
    ),
    labelLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp
    ),
    labelMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp
    ),
    labelSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Medium,
        fontSize = 11.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp
    )
)
```

### ui/theme/Theme.kt
```kotlin
package com.rtitracker.ui.theme

import android.app.Activity
import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.SideEffect
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalView
import androidx.core.view.WindowCompat

private val DarkColorScheme = darkColorScheme(
    primary = PrimaryDark,
    onPrimary = OnPrimaryDark,
    primaryContainer = PrimaryVariant,
    onPrimaryContainer = OnPrimary,
    secondary = SecondaryDark,
    onSecondary = OnSecondaryDark,
    secondaryContainer = SecondaryVariant,
    onSecondaryContainer = OnSecondary,
    background = BackgroundDark,
    onBackground = OnBackgroundDark,
    surface = SurfaceDark,
    onSurface = OnSurfaceDark,
    surfaceVariant = SurfaceDark,
    onSurfaceVariant = OnSurfaceDark,
    error = Error,
    onError = OnPrimary
)

private val LightColorScheme = lightColorScheme(
    primary = Primary,
    onPrimary = OnPrimary,
    primaryContainer = PrimaryLight,
    onPrimaryContainer = OnPrimary,
    secondary = Secondary,
    onSecondary = OnSecondary,
    secondaryContainer = SecondaryLight,
    onSecondaryContainer = OnSecondary,
    background = Background,
    onBackground = OnBackground,
    surface = Surface,
    onSurface = OnSurface,
    surfaceVariant = SurfaceVariant,
    onSurfaceVariant = OnSurfaceVariant,
    error = Error,
    onError = OnPrimary
)

@Composable
fun RTITrackerTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = false,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    
    val view = LocalView.current
    if (!view.isInEditMode) {
        SideEffect {
            val window = (view.context as Activity).window
            window.statusBarColor = colorScheme.primary.toArgb()
            WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = false
        }
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

### ui/components/StatusBadge.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.RTIStatus
import com.rtitracker.ui.theme.*

@Composable
fun StatusBadge(
    status: RTIStatus,
    modifier: Modifier = Modifier
) {
    val (backgroundColor, textColor) = getStatusColors(status)
    
    Text(
        text = status.displayName,
        style = MaterialTheme.typography.labelSmall,
        color = textColor,
        modifier = modifier
            .clip(RoundedCornerShape(4.dp))
            .background(backgroundColor)
            .padding(horizontal = 8.dp, vertical = 4.dp)
    )
}

@Composable
private fun getStatusColors(status: RTIStatus): Pair<Color, Color> {
    return when (status) {
        RTIStatus.FILED -> Pair(InfoLight, StatusFiled)
        RTIStatus.REPLY_RECEIVED -> Pair(SuccessLight, StatusReplyReceived)
        RTIStatus.NO_REPLY -> Pair(ErrorLight, StatusNoReply)
        RTIStatus.FIRST_APPEAL_FILED -> Pair(WarningLight, StatusFirstAppeal)
        RTIStatus.FAA_ORDER_RECEIVED -> Pair(Color(0xFFF3E5F5), StatusFAAOrder)
        RTIStatus.SECOND_APPEAL_FILED -> Pair(Color(0xFFE0F2F1), StatusSecondAppeal)
        RTIStatus.CLOSED -> Pair(Color(0xFFEEEEEE), StatusClosed)
    }
}
```

### ui/components/CountdownTimer.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.AccessTime
import androidx.compose.material.icons.filled.Warning
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import com.rtitracker.domain.util.DeadlineStatus
import com.rtitracker.ui.theme.*
import java.time.LocalDate
import java.time.format.DateTimeFormatter

@Composable
fun CountdownTimer(
    deadline: LocalDate,
    daysRemaining: Long,
    status: DeadlineStatus,
    label: String,
    modifier: Modifier = Modifier
) {
    val (backgroundColor, textColor, icon) = when (status) {
        DeadlineStatus.OVERDUE -> Triple(ErrorLight, Error, Icons.Default.Warning)
        DeadlineStatus.CRITICAL -> Triple(ErrorLight, Error, Icons.Default.Warning)
        DeadlineStatus.WARNING -> Triple(WarningLight, Warning, Icons.Default.AccessTime)
        DeadlineStatus.NORMAL -> Triple(SuccessLight, Success, Icons.Default.AccessTime)
    }

    Column(
        modifier = modifier
            .clip(RoundedCornerShape(8.dp))
            .background(backgroundColor)
            .padding(12.dp)
    ) {
        Row(
            verticalAlignment = Alignment.CenterVertically
        ) {
            Icon(
                imageVector = icon,
                contentDescription = null,
                tint = textColor,
                modifier = Modifier.size(16.dp)
            )
            Spacer(modifier = Modifier.width(4.dp))
            Text(
                text = label,
                style = MaterialTheme.typography.labelMedium,
                color = textColor
            )
        }
        
        Spacer(modifier = Modifier.height(4.dp))
        
        Text(
            text = deadline.format(DateTimeFormatter.ofPattern("dd MMM yyyy")),
            style = MaterialTheme.typography.bodyMedium,
            color = OnSurface
        )
        
        Spacer(modifier = Modifier.height(2.dp))
        
        Text(
            text = when {
                daysRemaining < 0 -> "${-daysRemaining} days overdue"
                daysRemaining == 0L -> "Due today"
                daysRemaining == 1L -> "1 day remaining"
                else -> "$daysRemaining days remaining"
            },
            style = MaterialTheme.typography.titleMedium,
            color = textColor
        )
    }
}
```

### ui/components/RTICard.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.ChevronRight
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.domain.util.DateCalculator
import com.rtitracker.ui.theme.*
import java.time.format.DateTimeFormatter

@Composable
fun RTICard(
    rti: RTIApplication,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")
    val daysRemaining = DateCalculator.getDaysRemaining(rti.pioResponseDeadline)
    val deadlineStatus = DateCalculator.getDeadlineStatus(rti.pioResponseDeadline)
    
    Card(
        modifier = modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
        elevation = CardDefaults.cardElevation(defaultElevation = 2.dp),
        colors = CardDefaults.cardColors(containerColor = Surface)
    ) {
        Column(
            modifier = Modifier.padding(16.dp)
        ) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Column(modifier = Modifier.weight(1f)) {
                    Text(
                        text = rti.referenceNumber,
                        style = MaterialTheme.typography.titleMedium,
                        color = Primary
                    )
                    Text(
                        text = rti.publicAuthority,
                        style = MaterialTheme.typography.bodyMedium,
                        color = OnSurfaceVariant,
                        maxLines = 1,
                        overflow = TextOverflow.Ellipsis
                    )
                }
                StatusBadge(status = rti.status)
            }
            
            Spacer(modifier = Modifier.height(12.dp))
            
            Text(
                text = rti.subject,
                style = MaterialTheme.typography.bodyLarge,
                maxLines = 2,
                overflow = TextOverflow.Ellipsis
            )
            
            Spacer(modifier = Modifier.height(12.dp))
            
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Column {
                    Text(
                        text = "Filed: ${rti.filingDate.format(dateFormatter)}",
                        style = MaterialTheme.typography.bodySmall,
                        color = OnSurfaceVariant
                    )
                    
                    val deadlineColor = when (deadlineStatus) {
                        com.rtitracker.domain.util.DeadlineStatus.OVERDUE -> Error
                        com.rtitracker.domain.util.DeadlineStatus.CRITICAL -> Error
                        com.rtitracker.domain.util.DeadlineStatus.WARNING -> Warning
                        com.rtitracker.domain.util.DeadlineStatus.NORMAL -> Success
                    }
                    
                    Text(
                        text = when {
                            daysRemaining < 0 -> "Overdue by ${-daysRemaining} days"
                            daysRemaining == 0L -> "Due today"
                            else -> "$daysRemaining days remaining"
                        },
                        style = MaterialTheme.typography.bodySmall,
                        color = deadlineColor
                    )
                }
                
                Icon(
                    imageVector = Icons.Default.ChevronRight,
                    contentDescription = "View details",
                    tint = OnSurfaceVariant
                )
            }
        }
    }
}
```

### ui/components/TimelineView.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.*
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.model.RTIStatus
import com.rtitracker.ui.theme.*
import java.time.LocalDate
import java.time.format.DateTimeFormatter

data class TimelineEvent(
    val title: String,
    val date: LocalDate?,
    val isCompleted: Boolean,
    val isCurrent: Boolean
)

@Composable
fun TimelineView(
    rti: RTIApplication,
    modifier: Modifier = Modifier
) {
    val events = buildTimelineEvents(rti)
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")
    
    Column(modifier = modifier) {
        events.forEachIndexed { index, event ->
            TimelineItem(
                event = event,
                dateFormatter = dateFormatter,
                isLast = index == events.lastIndex
            )
        }
    }
}

@Composable
private fun TimelineItem(
    event: TimelineEvent,
    dateFormatter: DateTimeFormatter,
    isLast: Boolean
) {
    val circleColor = when {
        event.isCompleted -> Success
        event.isCurrent -> Primary
        else -> OnSurfaceVariant.copy(alpha = 0.3f)
    }
    
    val lineColor = if (event.isCompleted) Success else OnSurfaceVariant.copy(alpha = 0.3f)
    
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .height(IntrinsicSize.Min)
    ) {
        // Timeline indicator
        Column(
            horizontalAlignment = Alignment.CenterHorizontally,
            modifier = Modifier.width(32.dp)
        ) {
            Canvas(
                modifier = Modifier.size(16.dp)
            ) {
                drawCircle(
                    color = circleColor,
                    radius = if (event.isCurrent) 8.dp.toPx() else 6.dp.toPx()
                )
                if (event.isCompleted || event.isCurrent) {
                    drawCircle(
                        color = Color.White,
                        radius = 3.dp.toPx()
                    )
                }
            }
            
            if (!isLast) {
                Canvas(
                    modifier = Modifier
                        .width(2.dp)
                        .weight(1f)
                        .padding(vertical = 4.dp)
                ) {
                    drawLine(
                        color = lineColor,
                        start = Offset(size.width / 2, 0f),
                        end = Offset(size.width / 2, size.height),
                        strokeWidth = 2.dp.toPx(),
                        cap = StrokeCap.Round
                    )
                }
            }
        }
        
        Spacer(modifier = Modifier.width(12.dp))
        
        // Event content
        Column(
            modifier = Modifier
                .weight(1f)
                .padding(bottom = if (isLast) 0.dp else 24.dp)
        ) {
            Text(
                text = event.title,
                style = MaterialTheme.typography.titleSmall,
                color = if (event.isCompleted || event.isCurrent) OnSurface else OnSurfaceVariant
            )
            
            event.date?.let { date ->
                Text(
                    text = date.format(dateFormatter),
                    style = MaterialTheme.typography.bodySmall,
                    color = OnSurfaceVariant
                )
            }
        }
    }
}

private fun buildTimelineEvents(rti: RTIApplication): List<TimelineEvent> {
    val events = mutableListOf<TimelineEvent>()
    
    // Filing
    events.add(
        TimelineEvent(
            title = "RTI Filed",
            date = rti.filingDate,
            isCompleted = true,
            isCurrent = rti.status == RTIStatus.FILED
        )
    )
    
    // PIO Response
    events.add(
        TimelineEvent(
            title = when (rti.status) {
                RTIStatus.REPLY_RECEIVED -> "Reply Received"
                RTIStatus.NO_REPLY -> "No Reply (Deadline Passed)"
                else -> "Awaiting PIO Response"
            },
            date = rti.pioResponseDate ?: rti.pioResponseDeadline,
            isCompleted = rti.status.order >= RTIStatus.REPLY_RECEIVED.order,
            isCurrent = rti.status == RTIStatus.REPLY_RECEIVED || rti.status == RTIStatus.NO_REPLY
        )
    )
    
    // First Appeal
    if (rti.status.order >= RTIStatus.FIRST_APPEAL_FILED.order || 
        rti.status == RTIStatus.NO_REPLY) {
        events.add(
            TimelineEvent(
                title = if (rti.status.order >= RTIStatus.FIRST_APPEAL_FILED.order) 
                    "First Appeal Filed" else "First Appeal Pending",
                date = rti.firstAppealDeadline,
                isCompleted = rti.status.order >= RTIStatus.FIRST_APPEAL_FILED.order,
                isCurrent = rti.status == RTIStatus.FIRST_APPEAL_FILED
            )
        )
    }
    
    // FAA Order
    if (rti.status.order >= RTIStatus.FAA_ORDER_RECEIVED.order) {
        events.add(
            TimelineEvent(
                title = "FAA Order Received",
                date = null,
                isCompleted = rti.status.order >= RTIStatus.FAA_ORDER_RECEIVED.order,
                isCurrent = rti.status == RTIStatus.FAA_ORDER_RECEIVED
            )
        )
    }
    
    // Second Appeal
    if (rti.status.order >= RTIStatus.SECOND_APPEAL_FILED.order) {
        events.add(
            TimelineEvent(
                title = "Second Appeal Filed",
                date = rti.secondAppealDeadline,
                isCompleted = rti.status.order >= RTIStatus.SECOND_APPEAL_FILED.order,
                isCurrent = rti.status == RTIStatus.SECOND_APPEAL_FILED
            )
        )
    }
    
    // Closed
    if (rti.status == RTIStatus.CLOSED) {
        events.add(
            TimelineEvent(
                title = "Case Closed",
                date = rti.closedDate,
                isCompleted = true,
                isCurrent = true
            )
        )
    }
    
    return events
}
```

### ui/components/DocumentItem.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.DocumentType
import com.rtitracker.ui.theme.*
import java.time.format.DateTimeFormatter

@Composable
fun DocumentItem(
    document: Document,
    onClick: () -> Unit,
    onDelete: () -> Unit,
    modifier: Modifier = Modifier
) {
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")
    
    Card(
        modifier = modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
        elevation = CardDefaults.cardElevation(defaultElevation = 1.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            // File type icon
            Box(
                modifier = Modifier
                    .size(48.dp)
                    .clip(RoundedCornerShape(8.dp))
                    .background(getDocumentTypeColor(document.documentType).copy(alpha = 0.1f)),
                contentAlignment = Alignment.Center
            ) {
                Icon(
                    imageVector = getDocumentIcon(document.mimeType),
                    contentDescription = null,
                    tint = getDocumentTypeColor(document.documentType),
                    modifier = Modifier.size(24.dp)
                )
            }
            
            Spacer(modifier = Modifier.width(12.dp))
            
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = document.name,
                    style = MaterialTheme.typography.titleSmall,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis
                )
                
                Text(
                    text = document.documentType.displayName,
                    style = MaterialTheme.typography.bodySmall,
                    color = getDocumentTypeColor(document.documentType)
                )
                
                Text(
                    text = "${formatFileSize(document.fileSize)} • ${document.uploadDate.format(dateFormatter)}",
                    style = MaterialTheme.typography.bodySmall,
                    color = OnSurfaceVariant
                )
            }
            
            IconButton(onClick = onDelete) {
                Icon(
                    imageVector = Icons.Default.Delete,
                    contentDescription = "Delete",
                    tint = Error
                )
            }
        }
    }
}

@Composable
private fun getDocumentIcon(mimeType: String): ImageVector {
    return when {
        mimeType.startsWith("image/") -> Icons.Default.Image
        mimeType == "application/pdf" -> Icons.Default.PictureAsPdf
        mimeType.contains("word") -> Icons.Default.Description
        else -> Icons.Default.InsertDriveFile
    }
}

@Composable
private fun getDocumentTypeColor(type: DocumentType): androidx.compose.ui.graphics.Color {
    return when (type) {
        DocumentType.RTI_APPLICATION -> Primary
        DocumentType.PIO_REPLY -> Success
        DocumentType.FIRST_APPEAL -> Warning
        DocumentType.FAA_ORDER -> StatusFAAOrder
        DocumentType.SECOND_APPEAL -> StatusSecondAppeal
        DocumentType.CIC_SIC_ORDER -> Info
        DocumentType.PAYMENT_RECEIPT -> Secondary
        DocumentType.OTHER -> OnSurfaceVariant
    }
}

private fun formatFileSize(bytes: Long): String {
    return when {
        bytes < 1024 -> "$bytes B"
        bytes < 1024 * 1024 -> "${bytes / 1024} KB"
        else -> "${bytes / (1024 * 1024)} MB"
    }
}
```

### ui/components/FilterChips.kt
```kotlin
package com.rtitracker.ui.components

import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.RTIStatus

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun StatusFilterChips(
    selectedStatus: RTIStatus?,
    onStatusSelected: (RTIStatus?) -> Unit,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .horizontalScroll(rememberScrollState()),
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        FilterChip(
            selected = selectedStatus == null,
            onClick = { onStatusSelected(null) },
            label = { Text("All") }
        )
        
        RTIStatus.entries.forEach { status ->
            FilterChip(
                selected = selectedStatus == status,
                onClick = { onStatusSelected(status) },
                label = { Text(status.displayName) }
            )
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun YearFilterChips(
    years: List<String>,
    selectedYear: String?,
    onYearSelected: (String?) -> Unit,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .horizontalScroll(rememberScrollState()),
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        FilterChip(
            selected = selectedYear == null,
            onClick = { onYearSelected(null) },
            label = { Text("All Years") }
        )
        
        years.forEach { year ->
            FilterChip(
                selected = selectedYear == year,
                onClick = { onYearSelected(year) },
                label = { Text(year) }
            )
        }
    }
}
```

### ui/navigation/RTINavigation.kt
```kotlin
package com.rtitracker.ui.navigation

import androidx.compose.runtime.Composable
import androidx.navigation.NavHostController
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.navArgument
import com.rtitracker.ui.screens.addrti.AddRTIScreen
import com.rtitracker.ui.screens.appeals.AppealScreen
import com.rtitracker.ui.screens.dashboard.DashboardScreen
import com.rtitracker.ui.screens.directory.CICDirectoryScreen
import com.rtitracker.ui.screens.documents.DocumentsScreen
import com.rtitracker.ui.screens.rtidetail.RTIDetailScreen
import com.rtitracker.ui.screens.rtilist.RTIListScreen
import com.rtitracker.ui.screens.settings.SettingsScreen
import com.rtitracker.ui.screens.templates.TemplatesScreen

sealed class Screen(val route: String) {
    object Dashboard : Screen("dashboard")
    object RTIList : Screen("rti_list")
    object AddRTI : Screen("add_rti")
    object EditRTI : Screen("edit_rti/{rtiId}") {
        fun createRoute(rtiId: Long) = "edit_rti/$rtiId"
    }
    object RTIDetail : Screen("rti_detail/{rtiId}") {
        fun createRoute(rtiId: Long) = "rti_detail/$rtiId"
    }
    object Documents : Screen("documents/{rtiId}") {
        fun createRoute(rtiId: Long) = "documents/$rtiId"
    }
    object Appeal : Screen("appeal/{rtiId}") {
        fun createRoute(rtiId: Long) = "appeal/$rtiId"
    }
    object Templates : Screen("templates")
    object Directory : Screen("directory")
    object Settings : Screen("settings")
}

@Composable
fun RTINavigation(
    navController: NavHostController
) {
    NavHost(
        navController = navController,
        startDestination = Screen.Dashboard.route
    ) {
        composable(Screen.Dashboard.route) {
            DashboardScreen(
                onNavigateToRTIList = { navController.navigate(Screen.RTIList.route) },
                onNavigateToAddRTI = { navController.navigate(Screen.AddRTI.route) },
                onNavigateToRTIDetail = { rtiId ->
                    navController.navigate(Screen.RTIDetail.createRoute(rtiId))
                },
                onNavigateToSettings = { navController.navigate(Screen.Settings.route) },
                onNavigateToDirectory = { navController.navigate(Screen.Directory.route) },
                onNavigateToTemplates = { navController.navigate(Screen.Templates.route) }
            )
        }
        
        composable(Screen.RTIList.route) {
            RTIListScreen(
                onNavigateBack = { navController.popBackStack() },
                onNavigateToRTIDetail = { rtiId ->
                    navController.navigate(Screen.RTIDetail.createRoute(rtiId))
                },
                onNavigateToAddRTI = { navController.navigate(Screen.AddRTI.route) }
            )
        }
        
        composable(Screen.AddRTI.route) {
            AddRTIScreen(
                onNavigateBack = { navController.popBackStack() },
                onRTISaved = { rtiId ->
                    navController.popBackStack()
                    navController.navigate(Screen.RTIDetail.createRoute(rtiId))
                }
            )
        }
        
        composable(
            route = Screen.EditRTI.route,
            arguments = listOf(navArgument("rtiId") { type = NavType.LongType })
        ) { backStackEntry ->
            val rtiId = backStackEntry.arguments?.getLong("rtiId") ?: return@composable
            AddRTIScreen(
                rtiId = rtiId,
                onNavigateBack = { navController.popBackStack() },
                onRTISaved = { navController.popBackStack() }
            )
        }
        
        composable(
            route = Screen.RTIDetail.route,
            arguments = listOf(navArgument("rtiId") { type = NavType.LongType })
        ) { backStackEntry ->
            val rtiId = backStackEntry.arguments?.getLong("rtiId") ?: return@composable
            RTIDetailScreen(
                rtiId = rtiId,
                onNavigateBack = { navController.popBackStack() },
                onNavigateToEdit = { navController.navigate(Screen.EditRTI.createRoute(rtiId)) },
                onNavigateToDocuments = { navController.navigate(Screen.Documents.createRoute(rtiId)) },
                onNavigateToAppeal = { navController.navigate(Screen.Appeal.createRoute(rtiId)) }
            )
        }
        
        composable(
            route = Screen.Documents.route,
            arguments = listOf(navArgument("rtiId") { type = NavType.LongType })
        ) { backStackEntry ->
            val rtiId = backStackEntry.arguments?.getLong("rtiId") ?: return@composable
            DocumentsScreen(
                rtiId = rtiId,
                onNavigateBack = { navController.popBackStack() }
            )
        }
        
        composable(
            route = Screen.Appeal.route,
            arguments = listOf(navArgument("rtiId") { type = NavType.LongType })
        ) { backStackEntry ->
            val rtiId = backStackEntry.arguments?.getLong("rtiId") ?: return@composable
            AppealScreen(
                rtiId = rtiId,
                onNavigateBack = { navController.popBackStack() }
            )
        }
        
        composable(Screen.Templates.route) {
            TemplatesScreen(
                onNavigateBack = { navController.popBackStack() }
            )
        }
        
        composable(Screen.Directory.route) {
            CICDirectoryScreen(
                onNavigateBack = { navController.popBackStack() }
            )
        }
        
        composable(Screen.Settings.route) {
            SettingsScreen(
                onNavigateBack = { navController.popBackStack() }
            )
        }
    }
}
```

### ui/screens/dashboard/DashboardViewModel.kt
```kotlin
package com.rtitracker.ui.screens.dashboard

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.repository.RTIRepository
import com.rtitracker.domain.usecase.DashboardStats
import com.rtitracker.domain.usecase.GetDashboardStatsUseCase
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class DashboardUiState(
    val stats: DashboardStats = DashboardStats(0, 0, 0, 0),
    val recentRTIs: List<RTIApplication> = emptyList(),
    val overdueRTIs: List<RTIApplication> = emptyList(),
    val isLoading: Boolean = true
)

@HiltViewModel
class DashboardViewModel @Inject constructor(
    private val repository: RTIRepository,
    private val getDashboardStatsUseCase: GetDashboardStatsUseCase
) : ViewModel() {

    private val _uiState = MutableStateFlow(DashboardUiState())
    val uiState: StateFlow<DashboardUiState> = _uiState.asStateFlow()

    init {
        loadDashboardData()
    }

    private fun loadDashboardData() {
        viewModelScope.launch {
            combine(
                getDashboardStatsUseCase(),
                repository.getAllRTIs(),
                repository.getOverdueRTIs()
            ) { stats, allRTIs, overdueRTIs ->
                DashboardUiState(
                    stats = stats,
                    recentRTIs = allRTIs.take(5),
                    overdueRTIs = overdueRTIs,
                    isLoading = false
                )
            }.collect { state ->
                _uiState.value = state
            }
        }
    }

    fun refresh() {
        _uiState.value = _uiState.value.copy(isLoading = true)
        loadDashboardData()
    }
}
```

### ui/screens/dashboard/DashboardScreen.kt
```kotlin
package com.rtitracker.ui.screens.dashboard

import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.domain.usecase.DashboardStats
import com.rtitracker.ui.components.RTICard
import com.rtitracker.ui.theme.*

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DashboardScreen(
    onNavigateToRTIList: () -> Unit,
    onNavigateToAddRTI: () -> Unit,
    onNavigateToRTIDetail: (Long) -> Unit,
    onNavigateToSettings: () -> Unit,
    onNavigateToDirectory: () -> Unit,
    onNavigateToTemplates: () -> Unit,
    viewModel: DashboardViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("RTI Tracker") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary
                ),
                actions = {
                    IconButton(onClick = onNavigateToSettings) {
                        Icon(
                            imageVector = Icons.Default.Settings,
                            contentDescription = "Settings",
                            tint = OnPrimary
                        )
                    }
                }
            )
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = onNavigateToAddRTI,
                containerColor = Secondary
            ) {
                Icon(
                    imageVector = Icons.Default.Add,
                    contentDescription = "Add RTI",
                    tint = OnSecondary
                )
            }
        }
    ) { paddingValues ->
        if (uiState.isLoading) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        } else {
            LazyColumn(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentPadding = PaddingValues(16.dp),
                verticalArrangement = Arrangement.spacedBy(16.dp)
            ) {
                // Stats Cards
                item {
                    StatsSection(stats = uiState.stats)
                }

                // Quick Actions
                item {
                    QuickActionsSection(
                        onNavigateToRTIList = onNavigateToRTIList,
                        onNavigateToDirectory = onNavigateToDirectory,
                        onNavigateToTemplates = onNavigateToTemplates
                    )
                }

                // Overdue RTIs
                if (uiState.overdueRTIs.isNotEmpty()) {
                    item {
                        Text(
                            text = "⚠️ Overdue RTIs",
                            style = MaterialTheme.typography.titleMedium,
                            color = Error
                        )
                    }

                    items(uiState.overdueRTIs.take(3)) { rti ->
                        RTICard(
                            rti = rti,
                            onClick = { onNavigateToRTIDetail(rti.id) }
                        )
                    }
                }

                // Recent RTIs
                if (uiState.recentRTIs.isNotEmpty()) {
                    item {
                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            horizontalArrangement = Arrangement.SpaceBetween,
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Text(
                                text = "Recent RTIs",
                                style = MaterialTheme.typography.titleMedium
                            )
                            TextButton(onClick = onNavigateToRTIList) {
                                Text("View All")
                            }
                        }
                    }

                    items(uiState.recentRTIs) { rti ->
                        RTICard(
                            rti = rti,
                            onClick = { onNavigateToRTIDetail(rti.id) }
                        )
                    }
                }

                // Empty state
                if (uiState.recentRTIs.isEmpty() && uiState.overdueRTIs.isEmpty()) {
                    item {
                        EmptyState(onNavigateToAddRTI = onNavigateToAddRTI)
                    }
                }
            }
        }
    }
}

@Composable
private fun StatsSection(stats: DashboardStats) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        StatCard(
            title = "Total",
            value = stats.totalRTIs.toString(),
            icon = Icons.Default.Description,
            backgroundColor = InfoLight,
            iconColor = Info,
            modifier = Modifier.weight(1f)
        )
        StatCard(
            title = "Pending",
            value = stats.pendingResponses.toString(),
            icon = Icons.Default.HourglassEmpty,
            backgroundColor = WarningLight,
            iconColor = Warning,
            modifier = Modifier.weight(1f)
        )
    }
    
    Spacer(modifier = Modifier.height(12.dp))
    
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        StatCard(
            title = "Overdue",
            value = stats.overdueRTIs.toString(),
            icon = Icons.Default.Warning,
            backgroundColor = ErrorLight,
            iconColor = Error,
            modifier = Modifier.weight(1f)
        )
        StatCard(
            title = "Appeals",
            value = stats.underAppeal.toString(),
            icon = Icons.Default.Gavel,
            backgroundColor = SuccessLight,
            iconColor = Success,
            modifier = Modifier.weight(1f)
        )
    }
}

@Composable
private fun StatCard(
    title: String,
    value: String,
    icon: ImageVector,
    backgroundColor: androidx.compose.ui.graphics.Color,
    iconColor: androidx.compose.ui.graphics.Color,
    modifier: Modifier = Modifier
) {
    Card(
        modifier = modifier,
        colors = CardDefaults.cardColors(containerColor = backgroundColor)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Icon(
                imageVector = icon,
                contentDescription = null,
                tint = iconColor,
                modifier = Modifier.size(32.dp)
            )
            Spacer(modifier = Modifier.width(12.dp))
            Column {
                Text(
                    text = value,
                    style = MaterialTheme.typography.headlineMedium,
                    color = iconColor
                )
                Text(
                    text = title,
                    style = MaterialTheme.typography.bodySmall,
                    color = OnSurfaceVariant
                )
            }
        }
    }
}

@Composable
private fun QuickActionsSection(
    onNavigateToRTIList: () -> Unit,
    onNavigateToDirectory: () -> Unit,
    onNavigateToTemplates: () -> Unit
) {
    Text(
        text = "Quick Actions",
        style = MaterialTheme.typography.titleMedium
    )
    
    Spacer(modifier = Modifier.height(8.dp))
    
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        QuickActionButton(
            icon = Icons.Default.List,
            label = "All RTIs",
            onClick = onNavigateToRTIList,
            modifier = Modifier.weight(1f)
        )
        QuickActionButton(
            icon = Icons.Default.ContactPhone,
            label = "CIC Directory",
            onClick = onNavigateToDirectory,
            modifier = Modifier.weight(1f)
        )
        QuickActionButton(
            icon = Icons.Default.Article,
            label = "Templates",
            onClick = onNavigateToTemplates,
            modifier = Modifier.weight(1f)
        )
    }
}

@Composable
private fun QuickActionButton(
    icon: ImageVector,
    label: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .clip(RoundedCornerShape(12.dp))
            .background(SurfaceVariant)
            .clickable(onClick = onClick)
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Icon(
            imageVector = icon,
            contentDescription = null,
            tint = Primary,
            modifier = Modifier.size(28.dp)
        )
        Spacer(modifier = Modifier.height(8.dp))
        Text(
            text = label,
            style = MaterialTheme.typography.labelMedium,
            color = OnSurface
        )
    }
}

@Composable
private fun EmptyState(onNavigateToAddRTI: () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(32.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Icon(
            imageVector = Icons.Default.Description,
            contentDescription = null,
            modifier = Modifier.size(64.dp),
            tint = OnSurfaceVariant
        )
        Spacer(modifier = Modifier.height(16.dp))
        Text(
            text = "No RTI applications yet",
            style = MaterialTheme.typography.titleMedium,
            color = OnSurfaceVariant
        )
        Spacer(modifier = Modifier.height(8.dp))
        Text(
            text = "Start tracking your RTI applications by adding your first one",
            style = MaterialTheme.typography.bodyMedium,
            color = OnSurfaceVariant
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = onNavigateToAddRTI) {
            Icon(imageVector = Icons.Default.Add, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("Add RTI")
        }
    }
}
```

### ui/screens/rtilist/RTIListViewModel.kt
```kotlin
package com.rtitracker.ui.screens.rtilist

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.model.RTIStatus
import com.rtitracker.data.repository.RTIRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class RTIListUiState(
    val rtis: List<RTIApplication> = emptyList(),
    val filteredRTIs: List<RTIApplication> = emptyList(),
    val years: List<String> = emptyList(),
    val authorities: List<String> = emptyList(),
    val selectedStatus: RTIStatus? = null,
    val selectedYear: String? = null,
    val searchQuery: String = "",
    val isLoading: Boolean = true
)

@HiltViewModel
class RTIListViewModel @Inject constructor(
    private val repository: RTIRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(RTIListUiState())
    val uiState: StateFlow<RTIListUiState> = _uiState.asStateFlow()

    init {
        loadData()
    }

    private fun loadData() {
        viewModelScope.launch {
            combine(
                repository.getAllRTIs(),
                repository.getDistinctYears(),
                repository.getDistinctAuthorities()
            ) { rtis, years, authorities ->
                _uiState.value.copy(
                    rtis = rtis,
                    filteredRTIs = rtis,
                    years = years,
                    authorities = authorities,
                    isLoading = false
                )
            }.collect { state ->
                _uiState.value = state
                applyFilters()
            }
        }
    }

    fun onSearchQueryChange(query: String) {
        _uiState.value = _uiState.value.copy(searchQuery = query)
        applyFilters()
    }

    fun onStatusFilterChange(status: RTIStatus?) {
        _uiState.value = _uiState.value.copy(selectedStatus = status)
        applyFilters()
    }

    fun onYearFilterChange(year: String?) {
        _uiState.value = _uiState.value.copy(selectedYear = year)
        applyFilters()
    }

    private fun applyFilters() {
        val currentState = _uiState.value
        var filtered = currentState.rtis

        // Apply search filter
        if (currentState.searchQuery.isNotBlank()) {
            val query = currentState.searchQuery.lowercase()
            filtered = filtered.filter { rti ->
                rti.publicAuthority.lowercase().contains(query) ||
                rti.subject.lowercase().contains(query) ||
                rti.referenceNumber.lowercase().contains(query) ||
                rti.description.lowercase().contains(query)
            }
        }

        // Apply status filter
        currentState.selectedStatus?.let { status ->
            filtered = filtered.filter { it.status == status }
        }

        // Apply year filter
        currentState.selectedYear?.let { year ->
            filtered = filtered.filter { it.filingDate.year.toString() == year }
        }

        _uiState.value = currentState.copy(filteredRTIs = filtered)
    }

    fun deleteRTI(rti: RTIApplication) {
        viewModelScope.launch {
            repository.deleteRTI(rti)
        }
    }
}
```

### ui/screens/rtilist/RTIListScreen.kt
```kotlin
package com.rtitracker.ui.screens.rtilist

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.ui.components.RTICard
import com.rtitracker.ui.components.StatusFilterChips
import com.rtitracker.ui.components.YearFilterChips
import com.rtitracker.ui.theme.*

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RTIListScreen(
    onNavigateBack: () -> Unit,
    onNavigateToRTIDetail: (Long) -> Unit,
    onNavigateToAddRTI: () -> Unit,
    viewModel: RTIListViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    var showFilters by remember { mutableStateOf(false) }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("My RTIs") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                actions = {
                    IconButton(onClick = { showFilters = !showFilters }) {
                        Icon(
                            imageVector = Icons.Default.FilterList,
                            contentDescription = "Filter"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary,
                    actionIconContentColor = OnPrimary
                )
            )
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = onNavigateToAddRTI,
                containerColor = Secondary
            ) {
                Icon(
                    imageVector = Icons.Default.Add,
                    contentDescription = "Add RTI",
                    tint = OnSecondary
                )
            }
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            // Search Bar
            OutlinedTextField(
                value = uiState.searchQuery,
                onValueChange = viewModel::onSearchQueryChange,
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                placeholder = { Text("Search RTIs...") },
                leadingIcon = {
                    Icon(
                        imageVector = Icons.Default.Search,
                        contentDescription = null
                    )
                },
                trailingIcon = {
                    if (uiState.searchQuery.isNotEmpty()) {
                        IconButton(onClick = { viewModel.onSearchQueryChange("") }) {
                            Icon(
                                imageVector = Icons.Default.Clear,
                                contentDescription = "Clear"
                            )
                        }
                    }
                },
                singleLine = true
            )

            // Filters
            if (showFilters) {
                Column(
                    modifier = Modifier.padding(horizontal = 16.dp)
                ) {
                    Text(
                        text = "Filter by Status",
                        style = MaterialTheme.typography.labelMedium,
                        color = OnSurfaceVariant
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    StatusFilterChips(
                        selectedStatus = uiState.selectedStatus,
                        onStatusSelected = viewModel::onStatusFilterChange
                    )

                    Spacer(modifier = Modifier.height(12.dp))

                    if (uiState.years.isNotEmpty()) {
                        Text(
                            text = "Filter by Year",
                            style = MaterialTheme.typography.labelMedium,
                            color = OnSurfaceVariant
                        )
                        Spacer(modifier = Modifier.height(8.dp))
                        YearFilterChips(
                            years = uiState.years,
                            selectedYear = uiState.selectedYear,
                            onYearSelected = viewModel::onYearFilterChange
                        )
                    }

                    Spacer(modifier = Modifier.height(12.dp))
                    HorizontalDivider()
                }
            }

            // RTI List
            if (uiState.isLoading) {
                Box(
                    modifier = Modifier.fillMaxSize(),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator()
                }
            } else if (uiState.filteredRTIs.isEmpty()) {
                Box(
                    modifier = Modifier.fillMaxSize(),
                    contentAlignment = Alignment.Center
                ) {
                    Column(
                        horizontalAlignment = Alignment.CenterHorizontally
                    ) {
                        Icon(
                            imageVector = Icons.Default.SearchOff,
                            contentDescription = null,
                            modifier = Modifier.size(48.dp),
                            tint = OnSurfaceVariant
                        )
                        Spacer(modifier = Modifier.height(8.dp))
                        Text(
                            text = "No RTIs found",
                            style = MaterialTheme.typography.bodyLarge,
                            color = OnSurfaceVariant
                        )
                    }
                }
            } else {
                LazyColumn(
                    contentPadding = PaddingValues(16.dp),
                    verticalArrangement = Arrangement.spacedBy(12.dp)
                ) {
                    items(
                        items = uiState.filteredRTIs,
                        key = { it.id }
                    ) { rti ->
                        RTICard(
                            rti = rti,
                            onClick = { onNavigateToRTIDetail(rti.id) }
                        )
                    }
                }
            }
        }
    }
}
```

### ui/screens/addrti/AddRTIViewModel.kt
```kotlin
package com.rtitracker.ui.screens.addrti

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.FilingMode
import com.rtitracker.data.model.RTIApplication
import com.rtitracker.data.model.RTIStatus
import com.rtitracker.data.repository.RTIRepository
import com.rtitracker.domain.util.DateCalculator
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import java.time.LocalDate
import javax.inject.Inject

data class AddRTIUiState(
    val publicAuthority: String = "",
    val department: String = "",
    val pioName: String = "",
    val pioDesignation: String = "",
    val filingDate: LocalDate = LocalDate.now(),
    val filingMode: FilingMode = FilingMode.ONLINE,
    val referenceNumber: String = "",
    val subject: String = "",
    val description: String = "",
    val isLifeLibertyCase: Boolean = false,
    val notes: String = "",
    val isEditing: Boolean = false,
    val isSaving: Boolean = false,
    val isLoading: Boolean = false,
    val error: String? = null,
    val validationErrors: Map<String, String> = emptyMap()
)

@HiltViewModel
class AddRTIViewModel @Inject constructor(
    private val repository: RTIRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val rtiId: Long? = savedStateHandle.get<Long>("rtiId")
    
    private val _uiState = MutableStateFlow(AddRTIUiState())
    val uiState: StateFlow<AddRTIUiState> = _uiState.asStateFlow()

    init {
        rtiId?.let { loadRTI(it) }
    }

    private fun loadRTI(id: Long) {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isLoading = true)
            repository.getRTIById(id).collect { rti ->
                rti?.let {
                    _uiState.value = _uiState.value.copy(
                        publicAuthority = it.publicAuthority,
                        department = it.department,
                        pioName = it.pioName ?: "",
                        pioDesignation = it.pioDesignation ?: "",
                        filingDate = it.filingDate,
                        filingMode = it.filingMode,
                        referenceNumber = it.referenceNumber,
                        subject = it.subject,
                        description = it.description,
                        isLifeLibertyCase = it.isLifeLibertyCase,
                        notes = it.notes ?: "",
                        isEditing = true,
                        isLoading = false
                    )
                }
            }
        }
    }

    fun onPublicAuthorityChange(value: String) {
        _uiState.value = _uiState.value.copy(
            publicAuthority = value,
            validationErrors = _uiState.value.validationErrors - "publicAuthority"
        )
    }

    fun onDepartmentChange(value: String) {
        _uiState.value = _uiState.value.copy(
            department = value,
            validationErrors = _uiState.value.validationErrors - "department"
        )
    }

    fun onPioNameChange(value: String) {
        _uiState.value = _uiState.value.copy(pioName = value)
    }

    fun onPioDesignationChange(value: String) {
        _uiState.value = _uiState.value.copy(pioDesignation = value)
    }

    fun onFilingDateChange(date: LocalDate) {
        _uiState.value = _uiState.value.copy(filingDate = date)
    }

    fun onFilingModeChange(mode: FilingMode) {
        _uiState.value = _uiState.value.copy(filingMode = mode)
    }

    fun onReferenceNumberChange(value: String) {
        _uiState.value = _uiState.value.copy(
            referenceNumber = value,
            validationErrors = _uiState.value.validationErrors - "referenceNumber"
        )
    }

    fun onSubjectChange(value: String) {
        _uiState.value = _uiState.value.copy(
            subject = value,
            validationErrors = _uiState.value.validationErrors - "subject"
        )
    }

    fun onDescriptionChange(value: String) {
        _uiState.value = _uiState.value.copy(
            description = value,
            validationErrors = _uiState.value.validationErrors - "description"
        )
    }

    fun onLifeLibertyCaseChange(value: Boolean) {
        _uiState.value = _uiState.value.copy(isLifeLibertyCase = value)
    }

    fun onNotesChange(value: String) {
        _uiState.value = _uiState.value.copy(notes = value)
    }

    private fun validate(): Boolean {
        val errors = mutableMapOf<String, String>()
        val state = _uiState.value

        if (state.publicAuthority.isBlank()) {
            errors["publicAuthority"] = "Public Authority is required"
        }
        if (state.department.isBlank()) {
            errors["department"] = "Department is required"
        }
        if (state.referenceNumber.isBlank()) {
            errors["referenceNumber"] = "Reference Number is required"
        }
        if (state.subject.isBlank()) {
            errors["subject"] = "Subject is required"
        }
        if (state.description.isBlank()) {
            errors["description"] = "Description is required"
        }

        _uiState.value = _uiState.value.copy(validationErrors = errors)
        return errors.isEmpty()
    }

    fun saveRTI(onSuccess: (Long) -> Unit) {
        if (!validate()) return

        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isSaving = true)
            
            try {
                val state = _uiState.value
                val deadlines = DateCalculator.calculateAllDeadlines(
                    state.filingDate,
                    state.isLifeLibertyCase
                )
                
                val rti = RTIApplication(
                    id = rtiId ?: 0,
                    publicAuthority = state.publicAuthority.trim(),
                    department = state.department.trim(),
                    pioName = state.pioName.takeIf { it.isNotBlank() }?.trim(),
                    pioDesignation = state.pioDesignation.takeIf { it.isNotBlank() }?.trim(),
                    filingDate = state.filingDate,
                    filingMode = state.filingMode,
                    referenceNumber = state.referenceNumber.trim(),
                    subject = state.subject.trim(),
                    description = state.description.trim(),
                    isLifeLibertyCase = state.isLifeLibertyCase,
                    status = RTIStatus.FILED,
                    pioResponseDeadline = deadlines.pioResponseDeadline,
                    firstAppealDeadline = deadlines.firstAppealDeadline,
                    notes = state.notes.takeIf { it.isNotBlank() }?.trim(),
                    updatedAt = LocalDate.now()
                )
                
                val savedId = repository.insertRTI(rti)
                _uiState.value = _uiState.value.copy(isSaving = false)
                onSuccess(if (rtiId != null) rtiId else savedId)
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isSaving = false,
                    error = e.message ?: "Failed to save RTI"
                )
            }
        }
    }

    fun clearError() {
        _uiState.value = _uiState.value.copy(error = null)
    }
}
```

### ui/screens/addrti/AddRTIScreen.kt
```kotlin
package com.rtitracker.ui.screens.addrti

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.data.model.FilingMode
import com.rtitracker.ui.theme.*
import java.time.LocalDate
import java.time.format.DateTimeFormatter

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AddRTIScreen(
    rtiId: Long? = null,
    onNavigateBack: () -> Unit,
    onRTISaved: (Long) -> Unit,
    viewModel: AddRTIViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    var showDatePicker by remember { mutableStateOf(false) }
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")

    Scaffold(
        topBar = {
            TopAppBar(
                title = { 
                    Text(if (uiState.isEditing) "Edit RTI" else "Add New RTI") 
                },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        if (uiState.isLoading) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        } else {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues)
                    .verticalScroll(rememberScrollState())
                    .padding(16.dp),
                verticalArrangement = Arrangement.spacedBy(16.dp)
            ) {
                // Public Authority
                OutlinedTextField(
                    value = uiState.publicAuthority,
                    onValueChange = viewModel::onPublicAuthorityChange,
                    label = { Text("Public Authority *") },
                    placeholder = { Text("e.g., Ministry of Finance") },
                    modifier = Modifier.fillMaxWidth(),
                    isError = uiState.validationErrors.containsKey("publicAuthority"),
                    supportingText = uiState.validationErrors["publicAuthority"]?.let {
                        { Text(it, color = Error) }
                    },
                    singleLine = true
                )

                // Department
                OutlinedTextField(
                    value = uiState.department,
                    onValueChange = viewModel::onDepartmentChange,
                    label = { Text("Department / Office *") },
                    placeholder = { Text("e.g., Department of Revenue") },
                    modifier = Modifier.fillMaxWidth(),
                    isError = uiState.validationErrors.containsKey("department"),
                    supportingText = uiState.validationErrors["department"]?.let {
                        { Text(it, color = Error) }
                    },
                    singleLine = true
                )

                // PIO Name (Optional)
                OutlinedTextField(
                    value = uiState.pioName,
                    onValueChange = viewModel::onPioNameChange,
                    label = { Text("PIO Name (Optional)") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                // PIO Designation (Optional)
                OutlinedTextField(
                    value = uiState.pioDesignation,
                    onValueChange = viewModel::onPioDesignationChange,
                    label = { Text("PIO Designation (Optional)") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                // Filing Date
                OutlinedTextField(
                    value = uiState.filingDate.format(dateFormatter),
                    onValueChange = {},
                    label = { Text("Date of Filing *") },
                    modifier = Modifier.fillMaxWidth(),
                    readOnly = true,
                    trailingIcon = {
                        IconButton(onClick = { showDatePicker = true }) {
                            Icon(
                                imageVector = Icons.Default.CalendarMonth,
                                contentDescription = "Select Date"
                            )
                        }
                    }
                )

                // Filing Mode
                Column {
                    Text(
                        text = "Mode of Filing",
                        style = MaterialTheme.typography.bodyMedium,
                        color = OnSurfaceVariant
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Row(
                        horizontalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        FilingMode.entries.forEach { mode ->
                            FilterChip(
                                selected = uiState.filingMode == mode,
                                onClick = { viewModel.onFilingModeChange(mode) },
                                label = { Text(mode.displayName) }
                            )
                        }
                    }
                }

                // Reference Number
                OutlinedTextField(
                    value = uiState.referenceNumber,
                    onValueChange = viewModel::onReferenceNumberChange,
                    label = { Text("RTI Reference Number *") },
                    placeholder = { Text("e.g., RTI/2024/12345") },
                    modifier = Modifier.fillMaxWidth(),
                    isError = uiState.validationErrors.containsKey("referenceNumber"),
                    supportingText = uiState.validationErrors["referenceNumber"]?.let {
                        { Text(it, color = Error) }
                    },
                    singleLine = true
                )

                // Subject
                OutlinedTextField(
                    value = uiState.subject,
                    onValueChange = viewModel::onSubjectChange,
                    label = { Text("Subject *") },
                    modifier = Modifier.fillMaxWidth(),
                    isError = uiState.validationErrors.containsKey("subject"),
                    supportingText = uiState.validationErrors["subject"]?.let {
                        { Text(it, color = Error) }
                    },
                    singleLine = true
                )

                // Description
                OutlinedTextField(
                    value = uiState.description,
                    onValueChange = viewModel::onDescriptionChange,
                    label = { Text("Brief Description *") },
                    modifier = Modifier
                        .fillMaxWidth()
                        .heightIn(min = 120.dp),
                    isError = uiState.validationErrors.containsKey("description"),
                    supportingText = uiState.validationErrors["description"]?.let {
                        { Text(it, color = Error) }
                    },
                    maxLines = 5
                )

                // Life & Liberty Case
                Row(
                    modifier = Modifier.fillMaxWidth(),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Checkbox(
                        checked = uiState.isLifeLibertyCase,
                        onCheckedChange = viewModel::onLifeLibertyCaseChange
                    )
                    Spacer(modifier = Modifier.width(8.dp))
                    Column {
                        Text(
                            text = "Life & Liberty Case",
                            style = MaterialTheme.typography.bodyMedium
                        )
                        Text(
                            text = "48 hours deadline applies",
                            style = MaterialTheme.typography.bodySmall,
                            color = OnSurfaceVariant
                        )
                    }
                }

                // Notes
                OutlinedTextField(
                    value = uiState.notes,
                    onValueChange = viewModel::onNotesChange,
                    label = { Text("Notes (Optional)") },
                    modifier = Modifier
                        .fillMaxWidth()
                        .heightIn(min = 80.dp),
                    maxLines = 3
                )

                // Save Button
                Button(
                    onClick = { viewModel.saveRTI(onRTISaved) },
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(56.dp),
                    enabled = !uiState.isSaving
                ) {
                    if (uiState.isSaving) {
                        CircularProgressIndicator(
                            modifier = Modifier.size(24.dp),
                            color = OnPrimary
                        )
                    } else {
                        Icon(
                            imageVector = Icons.Default.Save,
                            contentDescription = null
                        )
                        Spacer(modifier = Modifier.width(8.dp))
                        Text(if (uiState.isEditing) "Update RTI" else "Save RTI")
                    }
                }

                Spacer(modifier = Modifier.height(16.dp))
            }
        }

        // Date Picker Dialog
        if (showDatePicker) {
            val datePickerState = rememberDatePickerState(
                initialSelectedDateMillis = uiState.filingDate
                    .atStartOfDay()
                    .toInstant(java.time.ZoneOffset.UTC)
                    .toEpochMilli()
            )
            
            DatePickerDialog(
                onDismissRequest = { showDatePicker = false },
                confirmButton = {
                    TextButton(
                        onClick = {
                            datePickerState.selectedDateMillis?.let { millis ->
                                val date = java.time.Instant.ofEpochMilli(millis)
                                    .atZone(java.time.ZoneId.systemDefault())
                                    .toLocalDate()
                                viewModel.onFilingDateChange(date)
                            }
                            showDatePicker = false
                        }
                    ) {
                        Text("OK")
                    }
                },
                dismissButton = {
                    TextButton(onClick = { showDatePicker = false }) {
                        Text("Cancel")
                    }
                }
            ) {
                DatePicker(state = datePickerState)
            }
        }

        // Error Snackbar
        uiState.error?.let { error ->
            LaunchedEffect(error) {
                // Show snackbar
                viewModel.clearError()
            }
        }
    }
}
```

### ui/screens/rtidetail/RTIDetailViewModel.kt
```kotlin
package com.rtitracker.ui.screens.rtidetail

import android.content.Context
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.*
import com.rtitracker.data.repository.RTIRepository
import com.rtitracker.domain.usecase.CalculateDeadlinesUseCase
import com.rtitracker.domain.usecase.ExportRTIUseCase
import com.rtitracker.domain.usecase.RTIDeadlineInfo
import com.rtitracker.domain.util.DateCalculator
import dagger.hilt.android.lifecycle.HiltViewModel
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import java.io.File
import java.time.LocalDate
import javax.inject.Inject

data class RTIDetailUiState(
    val rti: RTIApplication? = null,
    val deadlineInfo: RTIDeadlineInfo? = null,
    val documents: List<Document> = emptyList(),
    val appeals: List<Appeal> = emptyList(),
    val isLoading: Boolean = true,
    val isExporting: Boolean = false,
    val exportedFile: File? = null,
    val error: String? = null
)

@HiltViewModel
class RTIDetailViewModel @Inject constructor(
    private val repository: RTIRepository,
    private val calculateDeadlinesUseCase: CalculateDeadlinesUseCase,
    private val exportRTIUseCase: ExportRTIUseCase,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val rtiId: Long = savedStateHandle.get<Long>("rtiId") ?: 0
    
    private val _uiState = MutableStateFlow(RTIDetailUiState())
    val uiState: StateFlow<RTIDetailUiState> = _uiState.asStateFlow()

    init {
        loadRTIDetails()
    }

    private fun loadRTIDetails() {
        viewModelScope.launch {
            combine(
                repository.getRTIById(rtiId),
                repository.getDocumentsByRTI(rtiId),
                repository.getAppealsByRTI(rtiId)
            ) { rti, documents, appeals ->
                val deadlineInfo = rti?.let { calculateDeadlinesUseCase(it) }
                RTIDetailUiState(
                    rti = rti,
                    deadlineInfo = deadlineInfo,
                    documents = documents,
                    appeals = appeals,
                    isLoading = false
                )
            }.collect { state ->
                _uiState.value = state
            }
        }
    }

    fun updateStatus(newStatus: RTIStatus, responseDate: LocalDate? = null) {
        viewModelScope.launch {
            _uiState.value.rti?.let { rti ->
                val updatedRTI = DateCalculator.updateDeadlinesForStatus(rti, newStatus, responseDate)
                repository.updateRTI(updatedRTI.copy(updatedAt = LocalDate.now()))
            }
        }
    }

    fun markReplyReceived(responseDate: LocalDate) {
        updateStatus(RTIStatus.REPLY_RECEIVED, responseDate)
    }

    fun markNoReply() {
        updateStatus(RTIStatus.NO_REPLY)
    }

    fun markClosed() {
        viewModelScope.launch {
            _uiState.value.rti?.let { rti ->
                repository.updateRTI(
                    rti.copy(
                        status = RTIStatus.CLOSED,
                        closedDate = LocalDate.now(),
                        updatedAt = LocalDate.now()
                    )
                )
            }
        }
    }

    fun deleteRTI(onDeleted: () -> Unit) {
        viewModelScope.launch {
            _uiState.value.rti?.let { rti ->
                repository.deleteRTI(rti)
                onDeleted()
            }
        }
    }

    fun exportToPdf() {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isExporting = true)
            val result = exportRTIUseCase.exportToPdf(rtiId)
            result.onSuccess { file ->
                _uiState.value = _uiState.value.copy(
                    isExporting = false,
                    exportedFile = file
                )
            }.onFailure { error ->
                _uiState.value = _uiState.value.copy(
                    isExporting = false,
                    error = error.message
                )
            }
        }
    }

    fun clearExportedFile() {
        _uiState.value = _uiState.value.copy(exportedFile = null)
    }

    fun clearError() {
        _uiState.value = _uiState.value.copy(error = null)
    }
}
```

### ui/screens/rtidetail/RTIDetailScreen.kt
```kotlin
package com.rtitracker.ui.screens.rtidetail

import android.content.Intent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.FileProvider
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.data.model.RTIStatus
import com.rtitracker.ui.components.*
import com.rtitracker.ui.theme.*
import java.time.LocalDate
import java.time.format.DateTimeFormatter

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RTIDetailScreen(
    rtiId: Long,
    onNavigateBack: () -> Unit,
    onNavigateToEdit: () -> Unit,
    onNavigateToDocuments: () -> Unit,
    onNavigateToAppeal: () -> Unit,
    viewModel: RTIDetailViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    val context = LocalContext.current
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")
    
    var showDeleteDialog by remember { mutableStateOf(false) }
    var showStatusDialog by remember { mutableStateOf(false) }
    var showDatePicker by remember { mutableStateOf(false) }
    var selectedDate by remember { mutableStateOf(LocalDate.now()) }

    // Handle exported file
    LaunchedEffect(uiState.exportedFile) {
        uiState.exportedFile?.let { file ->
            val uri = FileProvider.getUriForFile(
                context,
                "${context.packageName}.fileprovider",
                file
            )
            val intent = Intent(Intent.ACTION_VIEW).apply {
                setDataAndType(uri, "text/plain")
                addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
            }
            context.startActivity(Intent.createChooser(intent, "Open Report"))
            viewModel.clearExportedFile()
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("RTI Details") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                actions = {
                    IconButton(onClick = onNavigateToEdit) {
                        Icon(
                            imageVector = Icons.Default.Edit,
                            contentDescription = "Edit"
                        )
                    }
                    IconButton(onClick = { viewModel.exportToPdf() }) {
                        Icon(
                            imageVector = Icons.Default.Share,
                            contentDescription = "Export"
                        )
                    }
                    IconButton(onClick = { showDeleteDialog = true }) {
                        Icon(
                            imageVector = Icons.Default.Delete,
                            contentDescription = "Delete",
                            tint = Error
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary,
                    actionIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        if (uiState.isLoading) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        } else {
            uiState.rti?.let { rti ->
                Column(
                    modifier = Modifier
                        .fillMaxSize()
                        .padding(paddingValues)
                        .verticalScroll(rememberScrollState())
                        .padding(16.dp),
                    verticalArrangement = Arrangement.spacedBy(16.dp)
                ) {
                    // Header Card
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        colors = CardDefaults.cardColors(containerColor = Surface)
                    ) {
                        Column(
                            modifier = Modifier.padding(16.dp)
                        ) {
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = Arrangement.SpaceBetween,
                                verticalAlignment = Alignment.CenterVertically
                            ) {
                                Text(
                                    text = rti.referenceNumber,
                                    style = MaterialTheme.typography.titleLarge,
                                    color = Primary
                                )
                                StatusBadge(status = rti.status)
                            }
                            
                            Spacer(modifier = Modifier.height(8.dp))
                            
                            Text(
                                text = rti.publicAuthority,
                                style = MaterialTheme.typography.titleMedium
                            )
                            Text(
                                text = rti.department,
                                style = MaterialTheme.typography.bodyMedium,
                                color = OnSurfaceVariant
                            )
                            
                            if (rti.pioName != null || rti.pioDesignation != null) {
                                Spacer(modifier = Modifier.height(8.dp))
                                Text(
                                    text = "PIO: ${rti.pioName ?: ""} ${rti.pioDesignation?.let { "($it)" } ?: ""}",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurfaceVariant
                                )
                            }
                        }
                    }

                    // Subject & Description
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        colors = CardDefaults.cardColors(containerColor = Surface)
                    ) {
                        Column(
                            modifier = Modifier.padding(16.dp)
                        ) {
                            Text(
                                text = "Subject",
                                style = MaterialTheme.typography.labelMedium,
                                color = OnSurfaceVariant
                            )
                            Text(
                                text = rti.subject,
                                style = MaterialTheme.typography.bodyLarge
                            )
                            
                            Spacer(modifier = Modifier.height(12.dp))
                            
                            Text(
                                text = "Description",
                                style = MaterialTheme.typography.labelMedium,
                                color = OnSurfaceVariant
                            )
                            Text(
                                text = rti.description,
                                style = MaterialTheme.typography.bodyMedium
                            )
                        }
                    }

                    // Deadlines
                    uiState.deadlineInfo?.let { info ->
                        Text(
                            text = "Deadlines",
                            style = MaterialTheme.typography.titleMedium
                        )
                        
                        CountdownTimer(
                            deadline = info.pioDeadlineInfo.deadline,
                            daysRemaining = info.pioDeadlineInfo.daysRemaining,
                            status = info.pioDeadlineInfo.status,
                            label = "PIO Response Deadline"
                        )
                        
                        info.firstAppealDeadlineInfo?.let { appealInfo ->
                            CountdownTimer(
                                deadline = appealInfo.deadline,
                                daysRemaining = appealInfo.daysRemaining,
                                status = appealInfo.status,
                                label = "First Appeal Deadline"
                            )
                        }
                        
                        info.secondAppealDeadlineInfo?.let { appealInfo ->
                            CountdownTimer(
                                deadline = appealInfo.deadline,
                                daysRemaining = appealInfo.daysRemaining,
                                status = appealInfo.status,
                                label = "Second Appeal Deadline"
                            )
                        }
                        
                        // Penalty Info
                        if (info.pioDeadlineInfo.isOverdue && info.pioDeadlineInfo.potentialPenalty > 0) {
                            Card(
                                modifier = Modifier.fillMaxWidth(),
                                colors = CardDefaults.cardColors(containerColor = WarningLight)
                            ) {
                                Row(
                                    modifier = Modifier.padding(16.dp),
                                    verticalAlignment = Alignment.CenterVertically
                                ) {
                                    Icon(
                                        imageVector = Icons.Default.Info,
                                        contentDescription = null,
                                        tint = Warning
                                    )
                                    Spacer(modifier = Modifier.width(12.dp))
                                    Column {
                                        Text(
                                            text = "Potential Penalty",
                                            style = MaterialTheme.typography.labelMedium,
                                            color = Warning
                                        )
                                        Text(
                                            text = "₹${String.format("%.2f", info.pioDeadlineInfo.potentialPenalty)}",
                                            style = MaterialTheme.typography.titleMedium,
                                            color = Warning
                                        )
                                        Text(
                                            text = "As per Section 20 of RTI Act",
                                            style = MaterialTheme.typography.bodySmall,
                                            color = OnSurfaceVariant
                                        )
                                    }
                                }
                            }
                        }
                    }

                    // Timeline
                    Text(
                        text = "Timeline",
                        style = MaterialTheme.typography.titleMedium
                    )
                    
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        colors = CardDefaults.cardColors(containerColor = Surface)
                    ) {
                        TimelineView(
                            rti = rti,
                            modifier = Modifier.padding(16.dp)
                        )
                    }

                    // Actions
                    Text(
                        text = "Actions",
                        style = MaterialTheme.typography.titleMedium
                    )
                    
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        if (rti.status == RTIStatus.FILED) {
                            OutlinedButton(
                                onClick = { showStatusDialog = true },
                                modifier = Modifier.weight(1f)
                            ) {
                                Icon(
                                    imageVector = Icons.Default.CheckCircle,
                                    contentDescription = null,
                                    modifier = Modifier.size(18.dp)
                                )
                                Spacer(modifier = Modifier.width(4.dp))
                                Text("Mark Reply")
                            }
                        }
                        
                        if (rti.status in listOf(RTIStatus.NO_REPLY, RTIStatus.REPLY_RECEIVED, RTIStatus.FAA_ORDER_RECEIVED)) {
                            Button(
                                onClick = onNavigateToAppeal,
                                modifier = Modifier.weight(1f)
                            ) {
                                Icon(
                                    imageVector = Icons.Default.Gavel,
                                    contentDescription = null,
                                    modifier = Modifier.size(18.dp)
                                )
                                Spacer(modifier = Modifier.width(4.dp))
                                Text("File Appeal")
                            }
                        }
                    }
                    
                    OutlinedButton(
                        onClick = onNavigateToDocuments,
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Icon(
                            imageVector = Icons.Default.Folder,
                            contentDescription = null
                        )
                        Spacer(modifier = Modifier.width(8.dp))
                        Text("Documents (${uiState.documents.size})")
                    }

                    if (rti.status != RTIStatus.CLOSED) {
                        TextButton(
                            onClick = { viewModel.markClosed() },
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text("Mark as Closed", color = OnSurfaceVariant)
                        }
                    }

                    // Filing Info
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        colors = CardDefaults.cardColors(containerColor = SurfaceVariant)
                    ) {
                        Column(
                            modifier = Modifier.padding(16.dp)
                        ) {
                            Row {
                                Text(
                                    text = "Filing Date: ",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurfaceVariant
                                )
                                Text(
                                    text = rti.filingDate.format(dateFormatter),
                                    style = MaterialTheme.typography.bodySmall
                                )
                            }
                            Row {
                                Text(
                                    text = "Filing Mode: ",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurfaceVariant
                                )
                                Text(
                                    text = rti.filingMode.displayName,
                                    style = MaterialTheme.typography.bodySmall
                                )
                            }
                            if (rti.isLifeLibertyCase) {
                                Text(
                                    text = "⚡ Life & Liberty Case (48 hours deadline)",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = Warning
                                )
                            }
                        }
                    }

                    Spacer(modifier = Modifier.height(32.dp))
                }
            }
        }

        // Delete Confirmation Dialog
        if (showDeleteDialog) {
            AlertDialog(
                onDismissRequest = { showDeleteDialog = false },
                title = { Text("Delete RTI") },
                text = { Text("Are you sure you want to delete this RTI application? This action cannot be undone.") },
                confirmButton = {
                    TextButton(
                        onClick = {
                            viewModel.deleteRTI(onNavigateBack)
                            showDeleteDialog = false
                        }
                    ) {
                        Text("Delete", color = Error)
                    }
                },
                dismissButton = {
                    TextButton(onClick = { showDeleteDialog = false }) {
                        Text("Cancel")
                    }
                }
            )
        }

        // Status Update Dialog
        if (showStatusDialog) {
            AlertDialog(
                onDismissRequest = { showStatusDialog = false },
                title = { Text("Update Status") },
                text = {
                    Column {
                        Text("What happened with this RTI?")
                        Spacer(modifier = Modifier.height(16.dp))
                        
                        OutlinedButton(
                            onClick = {
                                showStatusDialog = false
                                showDatePicker = true
                            },
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text("Reply Received")
                        }
                        
                        Spacer(modifier = Modifier.height(8.dp))
                        
                        OutlinedButton(
                            onClick = {
                                viewModel.markNoReply()
                                showStatusDialog = false
                            },
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text("No Reply (Deadline Passed)")
                        }
                    }
                },
                confirmButton = {},
                dismissButton = {
                    TextButton(onClick = { showStatusDialog = false }) {
                        Text("Cancel")
                    }
                }
            )
        }

        // Date Picker for Response Date
        if (showDatePicker) {
            val datePickerState = rememberDatePickerState(
                initialSelectedDateMillis = System.currentTimeMillis()
            )
            
            DatePickerDialog(
                onDismissRequest = { showDatePicker = false },
                confirmButton = {
                    TextButton(
                        onClick = {
                            datePickerState.selectedDateMillis?.let { millis ->
                                val date = java.time.Instant.ofEpochMilli(millis)
                                    .atZone(java.time.ZoneId.systemDefault())
                                    .toLocalDate()
                                viewModel.markReplyReceived(date)
                            }
                            showDatePicker = false
                        }
                    ) {
                        Text("OK")
                    }
                },
                dismissButton = {
                    TextButton(onClick = { showDatePicker = false }) {
                        Text("Cancel")
                    }
                }
            ) {
                DatePicker(state = datePickerState)
            }
        }
    }
}
```

### ui/screens/documents/DocumentsViewModel.kt
```kotlin
package com.rtitracker.ui.screens.documents

import android.content.Context
import android.net.Uri
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.DocumentType
import com.rtitracker.data.repository.RTIRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import java.io.File
import java.io.FileOutputStream
import java.time.LocalDate
import javax.inject.Inject

data class DocumentsUiState(
    val documents: List<Document> = emptyList(),
    val isLoading: Boolean = true,
    val isUploading: Boolean = false,
    val error: String? = null
)

@HiltViewModel
class DocumentsViewModel @Inject constructor(
    private val repository: RTIRepository,
    @ApplicationContext private val context: Context,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    val rtiId: Long = savedStateHandle.get<Long>("rtiId") ?: 0
    
    private val _uiState = MutableStateFlow(DocumentsUiState())
    val uiState: StateFlow<DocumentsUiState> = _uiState.asStateFlow()

    init {
        loadDocuments()
    }

    private fun loadDocuments() {
        viewModelScope.launch {
            repository.getDocumentsByRTI(rtiId).collect { documents ->
                _uiState.value = _uiState.value.copy(
                    documents = documents,
                    isLoading = false
                )
            }
        }
    }

    fun uploadDocument(
        uri: Uri,
        documentType: DocumentType,
        description: String? = null
    ) {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isUploading = true)
            
            try {
                val file = withContext(Dispatchers.IO) {
                    copyFileToAppStorage(uri)
                }
                
                val document = Document(
                    rtiId = rtiId,
                    name = file.name,
                    filePath = file.absolutePath,
                    mimeType = context.contentResolver.getType(uri) ?: "application/octet-stream",
                    documentType = documentType,
                    fileSize = file.length(),
                    uploadDate = LocalDate.now(),
                    description = description
                )
                
                repository.insertDocument(document)
                _uiState.value = _uiState.value.copy(isUploading = false)
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isUploading = false,
                    error = e.message ?: "Failed to upload document"
                )
            }
        }
    }

    private fun copyFileToAppStorage(uri: Uri): File {
        val documentsDir = File(context.filesDir, "documents/$rtiId")
        if (!documentsDir.exists()) {
            documentsDir.mkdirs()
        }
        
        val fileName = getFileName(uri) ?: "document_${System.currentTimeMillis()}"
        val destinationFile = File(documentsDir, fileName)
        
        context.contentResolver.openInputStream(uri)?.use { inputStream ->
            FileOutputStream(destinationFile).use { outputStream ->
                inputStream.copyTo(outputStream)
            }
        }
        
        return destinationFile
    }

    private fun getFileName(uri: Uri): String? {
        var fileName: String? = null
        context.contentResolver.query(uri, null, null, null, null)?.use { cursor ->
            if (cursor.moveToFirst()) {
                val nameIndex = cursor.getColumnIndex(android.provider.OpenableColumns.DISPLAY_NAME)
                if (nameIndex >= 0) {
                    fileName = cursor.getString(nameIndex)
                }
            }
        }
        return fileName
    }

    fun deleteDocument(document: Document) {
        viewModelScope.launch {
            try {
                // Delete file from storage
                File(document.filePath).delete()
                // Delete from database
                repository.deleteDocument(document)
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    error = e.message ?: "Failed to delete document"
                )
            }
        }
    }

    fun clearError() {
        _uiState.value = _uiState.value.copy(error = null)
    }
}
```

### ui/screens/documents/DocumentsScreen.kt
```kotlin
package com.rtitracker.ui.screens.documents

import android.content.Intent
import android.net.Uri
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.FileProvider
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.data.model.Document
import com.rtitracker.data.model.DocumentType
import com.rtitracker.ui.components.DocumentItem
import com.rtitracker.ui.theme.*
import java.io.File

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DocumentsScreen(
    rtiId: Long,
    onNavigateBack: () -> Unit,
    viewModel: DocumentsViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    val context = LocalContext.current
    
    var showUploadDialog by remember { mutableStateOf(false) }
    var selectedDocumentType by remember { mutableStateOf(DocumentType.OTHER) }
    var selectedUri by remember { mutableStateOf<Uri?>(null) }
    var documentDescription by remember { mutableStateOf("") }

    val filePickerLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.GetContent()
    ) { uri ->
        uri?.let {
            selectedUri = it
            showUploadDialog = true
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Documents") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        },
        floatingActionButton = {
            FloatingActionButton(
                onClick = { filePickerLauncher.launch("*/*") },
                containerColor = Secondary
            ) {
                Icon(
                    imageVector = Icons.Default.Add,
                    contentDescription = "Add Document",
                    tint = OnSecondary
                )
            }
        }
    ) { paddingValues ->
        if (uiState.isLoading) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        } else if (uiState.documents.isEmpty()) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                Column(
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Icon(
                        imageVector = Icons.Default.Folder,
                        contentDescription = null,
                        modifier = Modifier.size(64.dp),
                        tint = OnSurfaceVariant
                    )
                    Spacer(modifier = Modifier.height(16.dp))
                    Text(
                        text = "No documents yet",
                        style = MaterialTheme.typography.titleMedium,
                        color = OnSurfaceVariant
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Text(
                        text = "Tap + to add documents",
                        style = MaterialTheme.typography.bodyMedium,
                        color = OnSurfaceVariant
                    )
                }
            }
        } else {
            LazyColumn(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentPadding = PaddingValues(16.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                // Group documents by type
                val groupedDocs = uiState.documents.groupBy { it.documentType }
                
                groupedDocs.forEach { (type, docs) ->
                    item {
                        Text(
                            text = type.displayName,
                            style = MaterialTheme.typography.titleSmall,
                            color = OnSurfaceVariant,
                            modifier = Modifier.padding(vertical = 8.dp)
                        )
                    }
                    
                    items(docs) { document ->
                        DocumentItem(
                            document = document,
                            onClick = {
                                // Open document
                                try {
                                    val file = File(document.filePath)
                                    val uri = FileProvider.getUriForFile(
                                        context,
                                        "${context.packageName}.fileprovider",
                                        file
                                    )
                                    val intent = Intent(Intent.ACTION_VIEW).apply {
                                        setDataAndType(uri, document.mimeType)
                                        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
                                    }
                                    context.startActivity(intent)
                                } catch (e: Exception) {
                                    // Handle error
                                }
                            },
                            onDelete = { viewModel.deleteDocument(document) }
                        )
                    }
                }
            }
        }

        // Upload Dialog
        if (showUploadDialog && selectedUri != null) {
            AlertDialog(
                onDismissRequest = { 
                    showUploadDialog = false
                    selectedUri = null
                    documentDescription = ""
                },
                title = { Text("Upload Document") },
                text = {
                    Column {
                        Text("Select document type:")
                        Spacer(modifier = Modifier.height(8.dp))
                        
                        DocumentType.entries.forEach { type ->
                            Row(
                                verticalAlignment = Alignment.CenterVertically,
                                modifier = Modifier.fillMaxWidth()
                            ) {
                                RadioButton(
                                    selected = selectedDocumentType == type,
                                    onClick = { selectedDocumentType = type }
                                )
                                Text(type.displayName)
                            }
                        }
                        
                        Spacer(modifier = Modifier.height(16.dp))
                        
                        OutlinedTextField(
                            value = documentDescription,
                            onValueChange = { documentDescription = it },
                            label = { Text("Description (Optional)") },
                            modifier = Modifier.fillMaxWidth()
                        )
                    }
                },
                confirmButton = {
                    Button(
                        onClick = {
                            selectedUri?.let { uri ->
                                viewModel.uploadDocument(
                                    uri = uri,
                                    documentType = selectedDocumentType,
                                    description = documentDescription.takeIf { it.isNotBlank() }
                                )
                            }
                            showUploadDialog = false
                            selectedUri = null
                            documentDescription = ""
                        },
                        enabled = !uiState.isUploading
                    ) {
                        if (uiState.isUploading) {
                            CircularProgressIndicator(
                                modifier = Modifier.size(16.dp),
                                strokeWidth = 2.dp
                            )
                        } else {
                            Text("Upload")
                        }
                    }
                },
                dismissButton = {
                    TextButton(
                        onClick = {
                            showUploadDialog = false
                            selectedUri = null
                            documentDescription = ""
                        }
                    ) {
                        Text("Cancel")
                    }
                }
            )
        }
    }
}
```

### ui/screens/appeals/AppealViewModel.kt
```kotlin
package com.rtitracker.ui.screens.appeals

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.model.*
import com.rtitracker.data.repository.RTIRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import java.time.LocalDate
import javax.inject.Inject

data class AppealUiState(
    val rti: RTIApplication? = null,
    val appeals: List<Appeal> = emptyList(),
    val appealType: AppealType = AppealType.FIRST_APPEAL,
    val filingDate: LocalDate = LocalDate.now(),
    val referenceNumber: String = "",
    val grounds: String = "",
    val appealAuthority: String = "",
    val isLoading: Boolean = true,
    val isSaving: Boolean = false,
    val error: String? = null
)

@HiltViewModel
class AppealViewModel @Inject constructor(
    private val repository: RTIRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val rtiId: Long = savedStateHandle.get<Long>("rtiId") ?: 0
    
    private val _uiState = MutableStateFlow(AppealUiState())
    val uiState: StateFlow<AppealUiState> = _uiState.asStateFlow()

    init {
        loadData()
    }

    private fun loadData() {
        viewModelScope.launch {
            combine(
                repository.getRTIById(rtiId),
                repository.getAppealsByRTI(rtiId)
            ) { rti, appeals ->
                val appealType = when {
                    appeals.any { it.appealType == AppealType.FIRST_APPEAL } -> AppealType.SECOND_APPEAL
                    else -> AppealType.FIRST_APPEAL
                }
                
                AppealUiState(
                    rti = rti,
                    appeals = appeals,
                    appealType = appealType,
                    appealAuthority = if (appealType == AppealType.FIRST_APPEAL) 
                        "First Appellate Authority" else "Central/State Information Commission",
                    isLoading = false
                )
            }.collect { state ->
                _uiState.value = state
            }
        }
    }

    fun onAppealTypeChange(type: AppealType) {
        _uiState.value = _uiState.value.copy(
            appealType = type,
            appealAuthority = if (type == AppealType.FIRST_APPEAL) 
                "First Appellate Authority" else "Central/State Information Commission"
        )
    }

    fun onFilingDateChange(date: LocalDate) {
        _uiState.value = _uiState.value.copy(filingDate = date)
    }

    fun onReferenceNumberChange(value: String) {
        _uiState.value = _uiState.value.copy(referenceNumber = value)
    }

    fun onGroundsChange(value: String) {
        _uiState.value = _uiState.value.copy(grounds = value)
    }

    fun onAppealAuthorityChange(value: String) {
        _uiState.value = _uiState.value.copy(appealAuthority = value)
    }

    fun saveAppeal(onSuccess: () -> Unit) {
        val state = _uiState.value
        
        if (state.grounds.isBlank()) {
            _uiState.value = _uiState.value.copy(error = "Please enter grounds for appeal")
            return
        }

        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isSaving = true)
            
            try {
                val appeal = Appeal(
                    rtiId = rtiId,
                    appealType = state.appealType,
                    filingDate = state.filingDate,
                    referenceNumber = state.referenceNumber.takeIf { it.isNotBlank() },
                    grounds = state.grounds,
                    appealAuthority = state.appealAuthority
                )
                
                repository.insertAppeal(appeal)
                
                // Update RTI status
                state.rti?.let { rti ->
                    val newStatus = when (state.appealType) {
                        AppealType.FIRST_APPEAL -> RTIStatus.FIRST_APPEAL_FILED
                        AppealType.SECOND_APPEAL -> RTIStatus.SECOND_APPEAL_FILED
                    }
                    repository.updateRTI(rti.copy(status = newStatus, updatedAt = LocalDate.now()))
                }
                
                _uiState.value = _uiState.value.copy(isSaving = false)
                onSuccess()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isSaving = false,
                    error = e.message ?: "Failed to save appeal"
                )
            }
        }
    }

    fun clearError() {
        _uiState.value = _uiState.value.copy(error = null)
    }
}
```

### ui/screens/appeals/AppealScreen.kt
```kotlin
package com.rtitracker.ui.screens.appeals

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.data.model.AppealType
import com.rtitracker.ui.theme.*
import java.time.format.DateTimeFormatter

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AppealScreen(
    rtiId: Long,
    onNavigateBack: () -> Unit,
    viewModel: AppealViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    var showDatePicker by remember { mutableStateOf(false) }
    val dateFormatter = DateTimeFormatter.ofPattern("dd MMM yyyy")

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("File Appeal") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        if (uiState.isLoading) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                contentAlignment = Alignment.Center
            ) {
                CircularProgressIndicator()
            }
        } else {
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues)
                    .verticalScroll(rememberScrollState())
                    .padding(16.dp),
                verticalArrangement = Arrangement.spacedBy(16.dp)
            ) {
                // RTI Info Card
                uiState.rti?.let { rti ->
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        colors = CardDefaults.cardColors(containerColor = SurfaceVariant)
                    ) {
                        Column(modifier = Modifier.padding(16.dp)) {
                            Text(
                                text = rti.referenceNumber,
                                style = MaterialTheme.typography.titleMedium,
                                color = Primary
                            )
                            Text(
                                text = rti.publicAuthority,
                                style = MaterialTheme.typography.bodyMedium
                            )
                            Text(
                                text = rti.subject,
                                style = MaterialTheme.typography.bodySmall,
                                color = OnSurfaceVariant
                            )
                        }
                    }
                }

                // Existing Appeals
                if (uiState.appeals.isNotEmpty()) {
                    Text(
                        text = "Previous Appeals",
                        style = MaterialTheme.typography.titleMedium
                    )
                    
                    uiState.appeals.forEach { appeal ->
                        Card(
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Column(modifier = Modifier.padding(16.dp)) {
                                Row(
                                    modifier = Modifier.fillMaxWidth(),
                                    horizontalArrangement = Arrangement.SpaceBetween
                                ) {
                                    Text(
                                        text = appeal.appealType.displayName,
                                        style = MaterialTheme.typography.titleSmall
                                    )
                                    Text(
                                        text = appeal.status.displayName,
                                        style = MaterialTheme.typography.labelMedium,
                                        color = Primary
                                    )
                                }
                                Text(
                                    text = "Filed: ${appeal.filingDate.format(dateFormatter)}",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurfaceVariant
                                )
                            }
                        }
                    }
                    
                    HorizontalDivider()
                }

                // New Appeal Form
                Text(
                    text = "File New Appeal",
                    style = MaterialTheme.typography.titleMedium
                )

                // Appeal Type
                Column {
                    Text(
                        text = "Appeal Type",
                        style = MaterialTheme.typography.bodyMedium,
                        color = OnSurfaceVariant
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                        AppealType.entries.forEach { type ->
                            FilterChip(
                                selected = uiState.appealType == type,
                                onClick = { viewModel.onAppealTypeChange(type) },
                                label = { Text(type.displayName) },
                                enabled = when (type) {
                                    AppealType.FIRST_APPEAL -> !uiState.appeals.any { it.appealType == AppealType.FIRST_APPEAL }
                                    AppealType.SECOND_APPEAL -> uiState.appeals.any { it.appealType == AppealType.FIRST_APPEAL }
                                }
                            )
                        }
                    }
                }

                // Filing Date
                OutlinedTextField(
                    value = uiState.filingDate.format(dateFormatter),
                    onValueChange = {},
                    label = { Text("Filing Date") },
                    modifier = Modifier.fillMaxWidth(),
                    readOnly = true,
                    trailingIcon = {
                        IconButton(onClick = { showDatePicker = true }) {
                            Icon(
                                imageVector = Icons.Default.CalendarMonth,
                                contentDescription = "Select Date"
                            )
                        }
                    }
                )

                // Reference Number
                OutlinedTextField(
                    value = uiState.referenceNumber,
                    onValueChange = viewModel::onReferenceNumberChange,
                    label = { Text("Appeal Reference Number (Optional)") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                // Appeal Authority
                OutlinedTextField(
                    value = uiState.appealAuthority,
                    onValueChange = viewModel::onAppealAuthorityChange,
                    label = { Text("Appeal Authority") },
                    modifier = Modifier.fillMaxWidth(),
                    singleLine = true
                )

                // Grounds for Appeal
                OutlinedTextField(
                    value = uiState.grounds,
                    onValueChange = viewModel::onGroundsChange,
                    label = { Text("Grounds for Appeal *") },
                    placeholder = { Text("Enter the reasons for filing this appeal...") },
                    modifier = Modifier
                        .fillMaxWidth()
                        .heightIn(min = 150.dp),
                    maxLines = 10
                )

                // Info Card
                Card(
                    modifier = Modifier.fillMaxWidth(),
                    colors = CardDefaults.cardColors(containerColor = InfoLight)
                ) {
                    Row(
                        modifier = Modifier.padding(16.dp),
                        verticalAlignment = Alignment.Top
                    ) {
                        Icon(
                            imageVector = Icons.Default.Info,
                            contentDescription = null,
                            tint = Info,
                            modifier = Modifier.size(20.dp)
                        )
                        Spacer(modifier = Modifier.width(12.dp))
                        Column {
                            if (uiState.appealType == AppealType.FIRST_APPEAL) {
                                Text(
                                    text = "First Appeal (Section 19)",
                                    style = MaterialTheme.typography.titleSmall,
                                    color = Info
                                )
                                Text(
                                    text = "Must be filed within 30 days from the date of receipt of decision or expiry of time limit.",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurface
                                )
                            } else {
                                Text(
                                    text = "Second Appeal (Section 19)",
                                    style = MaterialTheme.typography.titleSmall,
                                    color = Info
                                )
                                Text(
                                    text = "Must be filed within 90 days from the date of receipt of FAA decision or expiry of time limit.",
                                    style = MaterialTheme.typography.bodySmall,
                                    color = OnSurface
                                )
                            }
                        }
                    }
                }

                // Submit Button
                Button(
                    onClick = { viewModel.saveAppeal(onNavigateBack) },
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(56.dp),
                    enabled = !uiState.isSaving && uiState.grounds.isNotBlank()
                ) {
                    if (uiState.isSaving) {
                        CircularProgressIndicator(
                            modifier = Modifier.size(24.dp),
                            color = OnPrimary
                        )
                    } else {
                        Icon(
                            imageVector = Icons.Default.Gavel,
                            contentDescription = null
                        )
                        Spacer(modifier = Modifier.width(8.dp))
                        Text("File Appeal")
                    }
                }

                Spacer(modifier = Modifier.height(32.dp))
            }
        }

        // Date Picker
        if (showDatePicker) {
            val datePickerState = rememberDatePickerState(
                initialSelectedDateMillis = uiState.filingDate
                    .atStartOfDay()
                    .toInstant(java.time.ZoneOffset.UTC)
                    .toEpochMilli()
            )
            
            DatePickerDialog(
                onDismissRequest = { showDatePicker = false },
                confirmButton = {
                    TextButton(
                        onClick = {
                            datePickerState.selectedDateMillis?.let { millis ->
                                val date = java.time.Instant.ofEpochMilli(millis)
                                    .atZone(java.time.ZoneId.systemDefault())
                                    .toLocalDate()
                                viewModel.onFilingDateChange(date)
                            }
                            showDatePicker = false
                        }
                    ) {
                        Text("OK")
                    }
                },
                dismissButton = {
                    TextButton(onClick = { showDatePicker = false }) {
                        Text("Cancel")
                    }
                }
            ) {
                DatePicker(state = datePickerState)
            }
        }

        // Error handling
        uiState.error?.let { error ->
            LaunchedEffect(error) {
                viewModel.clearError()
            }
        }
    }
}
```

### ui/screens/directory/CICDirectoryScreen.kt
```kotlin
package com.rtitracker.ui.screens.directory

import android.content.Intent
import android.net.Uri
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.rtitracker.data.model.CICDirectory
import com.rtitracker.data.model.CICDirectoryEntry
import com.rtitracker.ui.theme.*

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun CICDirectoryScreen(
    onNavigateBack: () -> Unit
) {
    val context = LocalContext.current
    var searchQuery by remember { mutableStateOf("") }
    
    val filteredEntries = remember(searchQuery) {
        if (searchQuery.isBlank()) {
            CICDirectory.entries
        } else {
            CICDirectory.entries.filter { entry ->
                entry.state.contains(searchQuery, ignoreCase = true) ||
                entry.name.contains(searchQuery, ignoreCase = true)
            }
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("CIC/SIC Directory") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            // Search Bar
            OutlinedTextField(
                value = searchQuery,
                onValueChange = { searchQuery = it },
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                placeholder = { Text("Search by state...") },
                leadingIcon = {
                    Icon(
                        imageVector = Icons.Default.Search,
                        contentDescription = null
                    )
                },
                trailingIcon = {
                    if (searchQuery.isNotEmpty()) {
                        IconButton(onClick = { searchQuery = "" }) {
                            Icon(
                                imageVector = Icons.Default.Clear,
                                contentDescription = "Clear"
                            )
                        }
                    }
                },
                singleLine = true
            )

            LazyColumn(
                contentPadding = PaddingValues(horizontal = 16.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                // Central CIC first
                val centralEntry = filteredEntries.find { it.isCentral }
                centralEntry?.let { entry ->
                    item {
                        CICCard(
                            entry = entry,
                            onCall = { phone ->
                                val intent = Intent(Intent.ACTION_DIAL).apply {
                                    data = Uri.parse("tel:$phone")
                                }
                                context.startActivity(intent)
                            },
                            onEmail = { email ->
                                val intent = Intent(Intent.ACTION_SENDTO).apply {
                                    data = Uri.parse("mailto:$email")
                                }
                                context.startActivity(intent)
                            },
                            onWebsite = { website ->
                                val intent = Intent(Intent.ACTION_VIEW).apply {
                                    data = Uri.parse(website)
                                }
                                context.startActivity(intent)
                            },
                            isHighlighted = true
                        )
                    }
                    
                    item {
                        HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))
                        Text(
                            text = "State Information Commissions",
                            style = MaterialTheme.typography.titleSmall,
                            color = OnSurfaceVariant
                        )
                    }
                }

                // State SICs
                items(filteredEntries.filter { !it.isCentral }) { entry ->
                    CICCard(
                        entry = entry,
                        onCall = { phone ->
                            val intent = Intent(Intent.ACTION_DIAL).apply {
                                data = Uri.parse("tel:$phone")
                            }
                            context.startActivity(intent)
                        },
                        onEmail = { email ->
                            val intent = Intent(Intent.ACTION_SENDTO).apply {
                                data = Uri.parse("mailto:$email")
                            }
                            context.startActivity(intent)
                        },
                        onWebsite = { website ->
                            val intent = Intent(Intent.ACTION_VIEW).apply {
                                data = Uri.parse(website)
                            }
                            context.startActivity(intent)
                        }
                    )
                }
                
                item { Spacer(modifier = Modifier.height(16.dp)) }
            }
        }
    }
}

@Composable
private fun CICCard(
    entry: CICDirectoryEntry,
    onCall: (String) -> Unit,
    onEmail: (String) -> Unit,
    onWebsite: (String) -> Unit,
    isHighlighted: Boolean = false
) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(
            containerColor = if (isHighlighted) InfoLight else Surface
        )
    ) {
        Column(
            modifier = Modifier.padding(16.dp)
        ) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    text = entry.state,
                    style = MaterialTheme.typography.labelMedium,
                    color = if (isHighlighted) Info else OnSurfaceVariant
                )
                if (isHighlighted) {
                    AssistChip(
                        onClick = {},
                        label = { Text("Central") },
                        colors = AssistChipDefaults.assistChipColors(
                            containerColor = Info,
                            labelColor = OnPrimary
                        )
                    )
                }
            }
            
            Spacer(modifier = Modifier.height(4.dp))
            
            Text(
                text = entry.name,
                style = MaterialTheme.typography.titleSmall
            )
            
            Spacer(modifier = Modifier.height(8.dp))
            
            Text(
                text = entry.address,
                style = MaterialTheme.typography.bodySmall,
                color = OnSurfaceVariant
            )
            
            Spacer(modifier = Modifier.height(12.dp))
            
            Row(
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                entry.phone?.let { phone ->
                    AssistChip(
                        onClick = { onCall(phone) },
                        label = { Text("Call") },
                        leadingIcon = {
                            Icon(
                                imageVector = Icons.Default.Phone,
                                contentDescription = null,
                                modifier = Modifier.size(16.dp)
                            )
                        }
                    )
                }
                
                entry.email?.let { email ->
                    AssistChip(
                        onClick = { onEmail(email) },
                        label = { Text("Email") },
                        leadingIcon = {
                            Icon(
                                imageVector = Icons.Default.Email,
                                contentDescription = null,
                                modifier = Modifier.size(16.dp)
                            )
                        }
                    )
                }
                
                entry.website?.let { website ->
                    AssistChip(
                        onClick = { onWebsite(website) },
                        label = { Text("Website") },
                        leadingIcon = {
                            Icon(
                                imageVector = Icons.Default.Language,
                                contentDescription = null,
                                modifier = Modifier.size(16.dp)
                            )
                        }
                    )
                }
            }
        }
    }
}
```

### ui/screens/templates/TemplatesScreen.kt
```kotlin
package com.rtitracker.ui.screens.templates

import android.content.ClipData
import android.content.ClipboardManager
import android.content.Context
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.rtitracker.ui.theme.*

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TemplatesScreen(
    onNavigateBack: () -> Unit
) {
    val context = LocalContext.current
    var selectedTab by remember { mutableStateOf(0) }
    val tabs = listOf("First Appeal", "Second Appeal")

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Appeal Templates") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            TabRow(selectedTabIndex = selectedTab) {
                tabs.forEachIndexed { index, title ->
                    Tab(
                        selected = selectedTab == index,
                        onClick = { selectedTab = index },
                        text = { Text(title) }
                    )
                }
            }

            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .verticalScroll(rememberScrollState())
                    .padding(16.dp)
            ) {
                val template = if (selectedTab == 0) firstAppealTemplate else secondAppealTemplate
                
                Card(
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Column(
                        modifier = Modifier.padding(16.dp)
                    ) {
                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            horizontalArrangement = Arrangement.SpaceBetween,
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Text(
                                text = if (selectedTab == 0) "First Appeal Template" else "Second Appeal Template",
                                style = MaterialTheme.typography.titleMedium
                            )
                            IconButton(
                                onClick = {
                                    val clipboard = context.getSystemService(Context.CLIPBOARD_SERVICE) as ClipboardManager
                                    val clip = ClipData.newPlainText("Appeal Template", template)
                                    clipboard.setPrimaryClip(clip)
                                }
                            ) {
                                Icon(
                                    imageVector = Icons.Default.ContentCopy,
                                    contentDescription = "Copy"
                                )
                            }
                        }
                        
                        HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))
                        
                        Text(
                            text = template,
                            style = MaterialTheme.typography.bodyMedium
                        )
                    }
                }

                Spacer(modifier = Modifier.height(16.dp))

                // Instructions
                Card(
                    modifier = Modifier.fillMaxWidth(),
                    colors = CardDefaults.cardColors(containerColor = InfoLight)
                ) {
                    Column(
                        modifier = Modifier.padding(16.dp)
                    ) {
                        Row(
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Icon(
                                imageVector = Icons.Default.Info,
                                contentDescription = null,
                                tint = Info
                            )
                            Spacer(modifier = Modifier.width(8.dp))
                            Text(
                                text = "Instructions",
                                style = MaterialTheme.typography.titleSmall,
                                color = Info
                            )
                        }
                        
                        Spacer(modifier = Modifier.height(8.dp))
                        
                        Text(
                            text = """
                                1. Replace all [PLACEHOLDER] text with actual information
                                2. Ensure all dates are accurate
                                3. Attach copies of all relevant documents
                                4. Keep a copy of the appeal for your records
                                5. Send via registered post or submit in person
                            """.trimIndent(),
                            style = MaterialTheme.typography.bodySmall
                        )
                    }
                }

                // Timeline Info
                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(top = 16.dp),
                    colors = CardDefaults.cardColors(containerColor = WarningLight)
                ) {
                    Column(
                        modifier = Modifier.padding(16.dp)
                    ) {
                        Row(
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Icon(
                                imageVector = Icons.Default.Schedule,
                                contentDescription = null,
                                tint = Warning
                            )
                            Spacer(modifier = Modifier.width(8.dp))
                            Text(
                                text = "Important Timelines",
                                style = MaterialTheme.typography.titleSmall,
                                color = Warning
                            )
                        }
                        
                        Spacer(modifier = Modifier.height(8.dp))
                        
                        if (selectedTab == 0) {
                            Text(
                                text = """
                                    • First Appeal: Within 30 days from date of receipt of decision OR expiry of 30-day limit
                                    • FAA must dispose within 30 days (extendable by 15 days)
                                """.trimIndent(),
                                style = MaterialTheme.typography.bodySmall
                            )
                        } else {
                            Text(
                                text = """
                                    • Second Appeal: Within 90 days from date of receipt of FAA decision OR expiry of FAA disposal time
                                    • Filed with Central/State Information Commission
                                """.trimIndent(),
                                style = MaterialTheme.typography.bodySmall
                            )
                        }
                    }
                }
            }
        }
    }
}

private val firstAppealTemplate = """
To,
The First Appellate Authority,
[NAME OF THE PUBLIC AUTHORITY]
[ADDRESS]

Subject: First Appeal under Section 19(1) of RTI Act, 2005

Respected Sir/Madam,

I, [YOUR NAME], had filed an RTI application dated [DATE OF RTI APPLICATION] bearing reference number [RTI REFERENCE NUMBER] seeking the following information:

[BRIEFLY DESCRIBE THE INFORMATION SOUGHT]

The same was addressed to the Public Information Officer, [NAME OF PIO], [DEPARTMENT].

However, I am constrained to file this First Appeal for the following reasons:

☐ No response was received within the stipulated time period of 30 days
☐ The information provided was incomplete
☐ The information provided was incorrect
☐ Excessive fees were demanded
☐ The request was wrongly rejected

GROUNDS FOR APPEAL:
[PROVIDE DETAILED GROUNDS FOR YOUR APPEAL]

RELIEF SOUGHT:
I request the Hon'ble First Appellate Authority to:
1. Direct the PIO to provide complete and correct information
2. Take appropriate action against the PIO for [delay/non-compliance]
3. Any other relief deemed fit

I am attaching the following documents:
1. Copy of original RTI application
2. Copy of acknowledgment/receipt
3. Copy of PIO's response (if any)
4. [Any other relevant documents]

Place: [CITY]
Date: [DATE]

Yours faithfully,
[YOUR NAME]
[YOUR ADDRESS]
[YOUR CONTACT NUMBER]
[YOUR EMAIL]
""".trimIndent()

private val secondAppealTemplate = """
To,
The Central/State Information Commission
[ADDRESS OF CIC/SIC]

Subject: Second Appeal under Section 19(3) of RTI Act, 2005

Respected Sir/Madam,

PARTICULARS OF THE APPELLANT:
Name: [YOUR NAME]
Address: [YOUR ADDRESS]
Contact: [YOUR CONTACT NUMBER]
Email: [YOUR EMAIL]

PARTICULARS OF THE PUBLIC AUTHORITY:
Name: [NAME OF PUBLIC AUTHORITY]
Address: [ADDRESS OF PUBLIC AUTHORITY]

PARTICULARS OF PIO:
Name: [NAME OF PIO]
Designation: [DESIGNATION]

PARTICULARS OF FIRST APPELLATE AUTHORITY:
Name: [NAME OF FAA]
Designation: [DESIGNATION]

FACTS OF THE CASE:
1. RTI Application dated [DATE] with reference number [RTI REF NO.]
2. Information sought: [BRIEFLY DESCRIBE]
3. PIO's response dated [DATE] / No response received
4. First Appeal filed on [DATE]
5. FAA's decision dated [DATE] / No decision received

GROUNDS FOR SECOND APPEAL:
[PROVIDE DETAILED GROUNDS]

The First Appellate Authority has:
☐ Not passed any order within the stipulated time
☐ Passed an order which is contrary to law
☐ Failed to appreciate the facts
☐ [Other grounds]

RELIEF SOUGHT:
1. Set aside the order of the First Appellate Authority
2. Direct the PIO to furnish the information sought
3. Impose penalty on the PIO under Section 20 of RTI Act
4. Award compensation for damages suffered
5. Any other relief deemed fit and proper

DOCUMENTS ENCLOSED:
1. Copy of RTI Application
2. Copy of PIO's reply (if any)
3. Copy of First Appeal
4. Copy of FAA's order (if any)
5. [Any other relevant documents]

DECLARATION:
I hereby declare that the information given in this appeal is true and correct to the best of my knowledge and belief.

Place: [CITY]
Date: [DATE]

[YOUR SIGNATURE]
[YOUR NAME]
""".trimIndent()
```

### ui/screens/settings/SettingsViewModel.kt
```kotlin
package com.rtitracker.ui.screens.settings

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rtitracker.data.preferences.PreferencesManager
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

data class SettingsUiState(
    val notificationsEnabled: Boolean = true,
    val reminderDaysBefore: Int = 3,
    val darkModeEnabled: Boolean = false,
    val cloudBackupEnabled: Boolean = false,
    val isLoading: Boolean = true
)

@HiltViewModel
class SettingsViewModel @Inject constructor(
    private val preferencesManager: PreferencesManager
) : ViewModel() {

    private val _uiState = MutableStateFlow(SettingsUiState())
    val uiState: StateFlow<SettingsUiState> = _uiState.asStateFlow()

    init {
        loadSettings()
    }

    private fun loadSettings() {
        viewModelScope.launch {
            combine(
                preferencesManager.notificationsEnabled,
                preferencesManager.reminderDaysBefore,
                preferencesManager.darkModeEnabled,
                preferencesManager.cloudBackupEnabled
            ) { notifications, reminder, darkMode, cloudBackup ->
                SettingsUiState(
                    notificationsEnabled = notifications,
                    reminderDaysBefore = reminder,
                    darkModeEnabled = darkMode,
                    cloudBackupEnabled = cloudBackup,
                    isLoading = false
                )
            }.collect { state ->
                _uiState.value = state
            }
        }
    }

    fun setNotificationsEnabled(enabled: Boolean) {
        viewModelScope.launch {
            preferencesManager.setNotificationsEnabled(enabled)
        }
    }

    fun setReminderDaysBefore(days: Int) {
        viewModelScope.launch {
            preferencesManager.setReminderDaysBefore(days)
        }
    }

    fun setDarkModeEnabled(enabled: Boolean) {
        viewModelScope.launch {
            preferencesManager.setDarkModeEnabled(enabled)
        }
    }

    fun setCloudBackupEnabled(enabled: Boolean) {
        viewModelScope.launch {
            preferencesManager.setCloudBackupEnabled(enabled)
        }
    }
}
```

### ui/screens/settings/SettingsScreen.kt
```kotlin
package com.rtitracker.ui.screens.settings

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.hilt.navigation.compose.hiltViewModel
import com.rtitracker.ui.theme.*

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SettingsScreen(
    onNavigateBack: () -> Unit,
    viewModel: SettingsViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    var showReminderDialog by remember { mutableStateOf(false) }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Settings") },
                navigationIcon = {
                    IconButton(onClick = onNavigateBack) {
                        Icon(
                            imageVector = Icons.Default.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Primary,
                    titleContentColor = OnPrimary,
                    navigationIconContentColor = OnPrimary
                )
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .verticalScroll(rememberScrollState())
        ) {
            // Notifications Section
            SettingsSection(title = "Notifications") {
                SettingsSwitch(
                    title = "Enable Notifications",
                    subtitle = "Receive reminders for deadlines",
                    icon = Icons.Default.Notifications,
                    checked = uiState.notificationsEnabled,
                    onCheckedChange = viewModel::setNotificationsEnabled
                )
                
                SettingsItem(
                    title = "Reminder Before Deadline",
                    subtitle = "${uiState.reminderDaysBefore} days before",
                    icon = Icons.Default.Schedule,
                    onClick = { showReminderDialog = true },
                    enabled = uiState.notificationsEnabled
                )
            }

            HorizontalDivider()

            // Appearance Section
            SettingsSection(title = "Appearance") {
                SettingsSwitch(
                    title = "Dark Mode",
                    subtitle = "Use dark theme",
                    icon = Icons.Default.DarkMode,
                    checked = uiState.darkModeEnabled,
                    onCheckedChange = viewModel::setDarkModeEnabled
                )
            }

            HorizontalDivider()

            // Data Section
            SettingsSection(title = "Data & Privacy") {
                SettingsSwitch(
                    title = "Cloud Backup",
                    subtitle = "Backup data to cloud (Coming Soon)",
                    icon = Icons.Default.CloudUpload,
                    checked = uiState.cloudBackupEnabled,
                    onCheckedChange = viewModel::setCloudBackupEnabled,
                    enabled = false
                )
                
                SettingsItem(
                    title = "Export All Data",
                    subtitle = "Export your RTI data",
                    icon = Icons.Default.Download,
                    onClick = { /* TODO: Implement export */ }
                )
            }

            HorizontalDivider()

            // About Section
            SettingsSection(title = "About") {
                SettingsItem(
                    title = "Version",
                    subtitle = "1.0.0",
                    icon = Icons.Default.Info,
                    onClick = {}
                )
                
                SettingsItem(
                    title = "RTI Act Reference",
                    subtitle = "Learn about RTI Act, 2005",
                    icon = Icons.Default.MenuBook,
                    onClick = { /* TODO: Open RTI Act info */ }
                )
            }

            // Legal Disclaimer
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                colors = CardDefaults.cardColors(containerColor = SurfaceVariant)
            ) {
                Column(
                    modifier = Modifier.padding(16.dp)
                ) {
                    Text(
                        text = "Legal Disclaimer",
                        style = MaterialTheme.typography.titleSmall
                    )
                    Spacer(modifier = Modifier.height(8.dp))
                    Text(
                        text = "This app is designed to help track RTI applications. All calculations are based on the RTI Act, 2005. Please verify important dates with official sources. This app does not provide legal advice.",
                        style = MaterialTheme.typography.bodySmall,
                        color = OnSurfaceVariant
                    )
                }
            }
        }

        // Reminder Days Dialog
        if (showReminderDialog) {
            AlertDialog(
                onDismissRequest = { showReminderDialog = false },
                title = { Text("Reminder Before Deadline") },
                text = {
                    Column {
                        listOf(1, 2, 3, 5, 7).forEach { days ->
                            Row(
                                modifier = Modifier
                                    .fillMaxWidth()
                                    .padding(vertical = 4.dp),
                                verticalAlignment = Alignment.CenterVertically
                            ) {
                                RadioButton(
                                    selected = uiState.reminderDaysBefore == days,
                                    onClick = {
                                        viewModel.setReminderDaysBefore(days)
                                        showReminderDialog = false
                                    }
                                )
                                Text("$days day${if (days > 1) "s" else ""} before")
                            }
                        }
                    }
                },
                confirmButton = {
                    TextButton(onClick = { showReminderDialog = false }) {
                        Text("Cancel")
                    }
                }
            )
        }
    }
}

@Composable
private fun SettingsSection(
    title: String,
    content: @Composable ColumnScope.() -> Unit
) {
    Column(
        modifier = Modifier.padding(vertical = 8.dp)
    ) {
        Text(
            text = title,
            style = MaterialTheme.typography.titleSmall,
            color = Primary,
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
        )
        content()
    }
}

@Composable
private fun SettingsSwitch(
    title: String,
    subtitle: String,
    icon: androidx.compose.ui.graphics.vector.ImageVector,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    enabled: Boolean = true
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(
            imageVector = icon,
            contentDescription = null,
            tint = if (enabled) Primary else OnSurfaceVariant,
            modifier = Modifier.size(24.dp)
        )
        Spacer(modifier = Modifier.width(16.dp))
        Column(modifier = Modifier.weight(1f)) {
            Text(
                text = title,
                style = MaterialTheme.typography.bodyLarge,
                color = if (enabled) OnSurface else OnSurfaceVariant
            )
            Text(
                text = subtitle,
                style = MaterialTheme.typography.bodySmall,
                color = OnSurfaceVariant
            )
        }
        Switch(
            checked = checked,
            onCheckedChange = onCheckedChange,
            enabled = enabled
        )
    }
}

@Composable
private fun SettingsItem(
    title: String,
    subtitle: String,
    icon: androidx.compose.ui.graphics.vector.ImageVector,
    onClick: () -> Unit,
    enabled: Boolean = true
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(
            imageVector = icon,
            contentDescription = null,
            tint = if (enabled) Primary else OnSurfaceVariant,
            modifier = Modifier.size(24.dp)
        )
        Spacer(modifier = Modifier.width(16.dp))
        Column(modifier = Modifier.weight(1f)) {
            Text(
                text = title,
                style = MaterialTheme.typography.bodyLarge,
                color = if (enabled) OnSurface else OnSurfaceVariant
            )
            Text(
                text = subtitle,
                style = MaterialTheme.typography.bodySmall,
                color = OnSurfaceVariant
            )
        }
        Icon(
            imageVector = Icons.Default.ChevronRight,
            contentDescription = null,
            tint = OnSurfaceVariant
        )
    }
}
```

### service/ReminderWorker.kt
```kotlin
package com.rtitracker.service

import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat
import androidx.hilt.work.HiltWorker
import androidx.work.*
import com.rtitracker.R
import com.rtitracker.RTITrackerApplication
import com.rtitracker.data.preferences.PreferencesManager
import com.rtitracker.data.repository.RTIRepository
import com.rtitracker.ui.MainActivity
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject
import kotlinx.coroutines.flow.first
import java.time.LocalDate
import java.util.concurrent.TimeUnit

@HiltWorker
class ReminderWorker @AssistedInject constructor(
    @Assisted private val context: Context,
    @Assisted workerParams: WorkerParameters,
    private val repository: RTIRepository,
    private val preferencesManager: PreferencesManager
) : CoroutineWorker(context, workerParams) {

    override suspend fun doWork(): Result {
        val notificationsEnabled = preferencesManager.notificationsEnabled.first()
        if (!notificationsEnabled) return Result.success()

        val reminderDays = preferencesManager.reminderDaysBefore.first()
        val today = LocalDate.now()
        val reminderDate = today.plusDays(reminderDays.toLong())

        // Check for upcoming PIO deadlines
        val upcomingDeadlines = repository.getRTIsWithUpcomingDeadlines(today, reminderDate)
        upcomingDeadlines.forEach { rti ->
            sendNotification(
                title = "RTI Deadline Approaching",
                message = "Response deadline for ${rti.referenceNumber} is approaching",
                notificationId = rti.id.toInt()
            )
        }

        // Check for upcoming appeal deadlines
        val upcomingAppeals = repository.getRTIsWithUpcomingAppealDeadlines(today, reminderDate)
        upcomingAppeals.forEach { rti ->
            sendNotification(
                title = "Appeal Deadline Approaching",
                message = "First appeal deadline for ${rti.referenceNumber} is approaching",
                notificationId = rti.id.toInt() + 10000
            )
        }

        return Result.success()
    }

    private fun sendNotification(title: String, message: String, notificationId: Int) {
        val intent = Intent(context, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
        }
        val pendingIntent = PendingIntent.getActivity(
            context, 
            notificationId, 
            intent, 
            PendingIntent.FLAG_IMMUTABLE
        )

        val notification = NotificationCompat.Builder(context, RTITrackerApplication.NOTIFICATION_CHANNEL_ID)
            .setSmallIcon(R.drawable.ic_launcher_foreground)
            .setContentTitle(title)
            .setContentText(message)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .build()

        val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        notificationManager.notify(notificationId, notification)
    }

    companion object {
        const val WORK_NAME = "rti_reminder_work"

        fun schedule(context: Context) {
            val workRequest = PeriodicWorkRequestBuilder<ReminderWorker>(
                1, TimeUnit.DAYS
            )
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.NOT_REQUIRED)
                        .build()
                )
                .build()

            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                WORK_NAME,
                ExistingPeriodicWorkPolicy.KEEP,
                workRequest
            )
        }
    }
}
```

### service/BootReceiver.kt
```kotlin
package com.rtitracker.service

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent

class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == Intent.ACTION_BOOT_COMPLETED) {
            ReminderWorker.schedule(context)
        }
    }
}
```

### ui/MainActivity.kt
```kotlin
package com.rtitracker.ui

import android.Manifest
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.navigation.compose.rememberNavController
import com.rtitracker.data.preferences.PreferencesManager
import com.rtitracker.service.ReminderWorker
import com.rtitracker.ui.navigation.RTINavigation
import com.rtitracker.ui.theme.RTITrackerTheme
import dagger.hilt.android.AndroidEntryPoint
import javax.inject.Inject

@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    @Inject
    lateinit var preferencesManager: PreferencesManager

    private val requestPermissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->
        if (isGranted) {
            ReminderWorker.schedule(this)
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        requestNotificationPermission()
        
        setContent {
            val darkModeEnabled by preferencesManager.darkModeEnabled.collectAsState(initial = false)
            
            RTITrackerTheme(darkTheme = darkModeEnabled) {
                