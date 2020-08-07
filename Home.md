Welcome to the particleman wiki!

Alpha builds are currently available for Forge 1.12.

Installation (using ForgeGradle 3)

```
repositories {
    maven { url 'https://repo.repsy.io/mvn/fadookie/particleman' }
}

dependencies {
    implementation fg.deobf('com.eliotlash.particleman:forge-1.12.2-particleman:0.+')
}
```