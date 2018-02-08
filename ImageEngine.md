## Image Engine
### Built-in Image Engines
There are two built-in image engines:

+ GlideEngine
+ PicassoEngine

Use any image engine like this:

```kotlin
Charles.from(this@MainActivity)
        ...
        .imageEngine(GlideEngine()) // or PicassoEngine()
        ...
        .forResult(REQUEST_CODE_CHOOSE)
```

Proguard rules are listed in the [README](https://github.com/TonnyL/Charles/blob/master/README.md).

### Custom Image Engine
Implement `ImageEngine` to create your own image engine.

For example, if you want to use [Glide](https://github.com/bumptech/glide) v4's [generated API](https://bumptech.github.io/glide/doc/generatedapi.html#using-the-generated-api), you could define a class like below:

```kotlin
class GlideLoader : ImageEngine {

    override fun loadImage(context: Context, imageView: ImageView, uri: Uri) {
        GlideApp.with(context)
                .load(uri)
                .centerCrop()
                .into(imageView)
    }

}
```

See [Here](https://github.com/TonnyL/Charles/blob/master/sample/src/main/java/io/github/tonnyl/sample/Glide.kt) for complete code.