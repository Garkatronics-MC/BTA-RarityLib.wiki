# Import
##### build.gradle
```gradle
repositories {
   maven { url = "https://jitpack.io" }
}
dependencies {
   modImplementation "com.github.Garkatron:RarityLib:${project.rarity_lib_version}"
}
```
##### gradle.properties
```gradle
mod_version = release_tag_name
```
