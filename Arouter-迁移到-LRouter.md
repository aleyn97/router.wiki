# 手动迁移
在 build.gradle 文件中删除 ARouter 相关引用，并添加 LRouter 引用。完成之后可以编译下项目，这时所有使用到 ARouter的类都会有报错。根据报错信息来定位要修改的类文件。
## 1，删除初始化代码
删除 Application 中的 `ARouter.init(context)` 初始化代码。LRouter 会自动初始化不用声明
## 2，路由相关迁移
首先替换包名，把所有使用到 ARouter 的类包名替换成 LRouter的包名：

```kotlin

import com.alibaba.android.arouter.launcher.ARouter //替换成：import com.aleyn.router.LRouter
import com.alibaba.android.arouter.facade.annotation.Autowired //替换成：import com.aleyn.annotation.Autowired
import com.alibaba.android.arouter.facade.annotation.Route //替换成：import com.aleyn.annotation.Route

```

把类中 `ARouter.getInstance()` 改为 `LRouter`。

## 3，IProvider 迁移
* 移除 IProvider 接口：
```kotlin
interface IUserProvider : IProvider {
    //... 
}

// 修改后
interface IUserProvider  {
    //... 
}
```
* IProvider 实现类修改

删除 Router 注解，并添加 @Singleton 注解。删除 init 方法

```kotlin
//修改前
@Route(path = "XXX")
class UserProviderImpl : IUserProvider {
    override fun init(context: Context?) {
     //...
    }
}

//修改后

@Singleton
class UserProviderImpl : IUserProvider {
  //...
}
```
* 修改获取方式

如果通过类型获取，可以不作修改

```kotlin

//通过注解注入（与 ARouter 相同）
@Autowired
lateinit var userProvider: IUserProvider

//不通过注解
private val userProvider = get<IUserProvider>()

// 不通过注解，懒加载获取
private val userProvider by inject<IUserProvider>()

````
以上三种写法都是通过类型来注入的，根据自己需求，选其中一个即可


如果通过 name 来注入，则要在实现类加上 @Qualifier 注解：
```kotlin
@Autowired(name = "XXX")
lateinit var userProvider: IUserProvider

@Qualifier("XXX")// Autowired 指定 name 时，添加此注解
@Singleton
class UserProviderImpl : IUserProvider {
  //...
}
````

* 直接获取方式

```kotlin
// 修改前
 val service = ARouter.getInstance().navigation(IUserProvider::class.java)
// 修改后
 val service = LRouter.getByType<IUserProvider>()// 通过类型获取 
 val service2 = LRouter.getByType<IUserProvider>(sq("XXX"))// 通过 name 获取

//如果是在 Activity 或者Fragment 中 可以直接这样写 
 val service3 = get<IUserProvider>()
```

说明下 IProvider 的 init方法。ARouter 文档中有这么句话
> 某一服务可能在App整个生命周期中都不会用到，服务只有被调用的时候才会触发初始化操作。

可以看到 IProvider init 方法只有在第一次用到才触发。
而 LRouter 中 @Singleton 注解的类 默认是懒加载的。第一次使用到才创建。所以如果有使用到 IProvider 的init 方法的话。

只需要把 代码写在类的构造方法中去就可以了

```kotlin
@Singleton
class UserProviderImpl : IUserProvider {

   init {
     // Copy the IProvider init code here
   }

  //...
}
```
## 4，模块初始化迁移

如果有使用到 ARouter 提供的初始化功能。比如 `DegradeService ` 的init 方法，会在 ARouter 初始化的时候调用。有些可能会在这里放一些SDK的初始化。

那么就需要新建初始化类，实现 `LRouterInitializer` 接口，并添加 @Initializer 注解。

```kotlin
@Initializer(priority = 1)//priority 初始化优先级，优先级高，先执行
class MainModuleInit : LRouterInitializer {

    override fun create(context: Context) {
        Log.d("MainModelInit", "create: main Init")
    }

}
```

每个Module 都可声明初始化类，都会在 Applicarion 初始化之前执行完成。默认在主线程初始化，如果有耗时操作，可以申明成异步。

**项目中如果有 使用到 Google 的 `androidx.startup.startup` 也可以用LRouter 的初始化替换掉 `androidx.startup.startup`**

## 5，拦截器迁移

拦截器差别不大，只需要修改为 `LRouterInterceptor ` 接口，并去掉注解中的 name值，LRouter没有保留 name

```kotlin
@Interceptor(3)// 值越大，越先执行
class XXXInterceptor : LRouterInterceptor {

    override fun intercept(navigator: Navigator): Navigator {
        // handle....
        return navigator
       //当需要导航中断时，直接 return null。
    }
}
```
