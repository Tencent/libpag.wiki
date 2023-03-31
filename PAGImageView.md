
## 背景

针对UI场景，往往会存在多个PAG、同时性能和内存需要更极致的优化，在这种情况下，我们提供了新的PAGImageView，使用缓存来加速渲染。

整个生命周期只需要走一次OpenGL的实时渲染，后续都走磁盘缓存。重启App仍然有效。

这种模式大大的降低了硬解解码器兼容性问题带来的随机crash，同时显著的降低了内存占用。整体稳定性和性能都有比较好的提升。

## 实现原理

PAG内部主要通过把每一帧的数据缓存成文件来加速，缓存的文件直接就是解码以后的数据，当再次加载的时候不需要去解码，所以速度非常快。

当把实时渲染切换到纯文件读取的时候，我们就可以减少掉因为实时渲染而引入的OpenGL显存、以及PAG底层的Native缓存的占用，这里又会大大的降低整体内存占用。

我们使用缓存来换取性能提升，对于缓存这里我们也做了两方面的优化：

1. 只会缓存View大小的文件，减少缓存大小。

2. 针对解码后的数据仍然比较大的情况，内部采用了LZ4的压缩方法，比较好的平衡了速度和压缩比的问题。在保证比较高压缩比的情况下，仍然有比较快的速度。

文件缓存是和PAG对应的，所以当再次加载PAG的时候是可以直接去读取缓存的，不需要再次渲染。二次加载的CPU和内存占用都会很好。

## 适合场景

对于需要高性能、低内存占用、高稳定性的场景，使用一定的磁盘缓存可以带来很大的优势。

比如列表场景，需要加载大量的PAG文件，这时候PAGImageView会有明显的优势。

另外比如有些App会在Tab的图片里面使用，常驻并且很少去更换的场景，一次加载就可以带来后续的持续高性能。

另外对于PAGImageView我们提供了全内存缓存的场景，这种模式下，我们会直接把数据存在内存，会有更快的加载速度。适合于尺寸较小，帧数较少，同时又要更极致性能要求的场景。

## 具体用法

### 普通View中使用

#### Android

MultiplePAGImageViewActivity的这个例子演示了在xml中作为普通View的使用场景。

像普通View一样在xml中声明

```xml
<org.libpag.PAGImageView
        android:id="@+id/pagView1"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1" />
```

在代码中给PAGImageView设置相应参数

```java
void fireImageView(int id, String path) {
    // 从xml查找View
    PAGImageView view = findViewById(id);
    // 设置PAG文件路径，和PAGView一样，接受来自assets和sdcard的两种路径
    view.setPath(path);
    // 设置动画的循环次数，-1为无限循环
    view.setRepeatCount(-1);
    // 播放动画
    view.play();
}
```
#### iOS
```
PAGImageView* pagImageView = [[PAGImageView alloc] initWithFrame:CGRectMake(x, y, w, h)];
[pagImageView setPath:[[NSBundle mainBundle] pathForResource:pagPath];
[pagImageView setCacheAllFramesInMemory:NO];
[pagImageView setRepeatCount:-1];
[pagImageView play];

```

### ListView中使用

#### Android
PAGImageViewListActivity的这个例子演示了在ListView/GridView中的使用场景

在List的item中像普通view一样去申明

```xml
<org.libpag.PAGImageView
    android:id="@+id/pagView"
    android:layout_width="wrap_content"
    android:layout_height="match_parent"/>
```

在RecyclerView.Adapter中初始化并播放View

```java
@Override
public void onBindViewHolder(ViewHolder viewHolder, final int position) {
    viewHolder.getView().setPath(mDataSet[position]);
    viewHolder.getView().setRepeatCount(-1);
    viewHolder.getView().play();
}
```
#### iOS

```
#define WIDTH  100
@interface PAGCell : UITableViewCell
@property (nonatomic,strong) PAGImageView* pagImageView;
@property (nonatomic,strong) NSString* filePath;
@end

@implementation PAGCell

- (instancetype)initWithStyle:(UITableViewCellStyle)style reuseIdentifier:(NSString *)reuseIdentifier {
  if (self = [super initWithStyle:style reuseIdentifier:reuseIdentifier]) {
  self.pagImageView = [[PAGImageView alloc] initWithFrame:CGRectMake(20, 0, WIDTH, WIDTH)];
  [self.contentView addSubview:self.pagImageView];
  }
  return self;
 }

- (void)setFilePath:(NSString *)filePath {
  if ([filePath length] > 0) {
  [self.pagImageView setPath:filePath];
  [self.pagImageView setCacheAllFramesInMemory:NO];
  [self.pagImageView setRepeatCount:-1];
  [self.pagImageView play];
  }
 }
@end
```

### 其他配置

#### memoryCache

PAGImageView默认是会开启磁盘缓存的，但是对于内存缓存考虑内存限制，默认是关闭的。

如果需要开启可以调用Api去打开

```java
// Android
public void setCacheAllFramesInMemory(boolean enable);
// iOS
- (void)setCacheAllFramesInMemory:(BOOL)enable;
```

这个接口会显著的提高内存占用，使用时候要评估好具体场景是否适合。

#### renderScale

对于低端机型可能性能有限制，不太需要绘制太高清晰度时，可以去考虑设置renderScale，这里可以同时降低CPU和内存占用。

在渲染或者缓存但是时候，输出尺寸会叠加上这个比率，比如原始尺寸100*100，但是设置了0.5的renderScale，那尺寸就会变成50**50.

```java
// Android
public void setRenderScale(float renderScale);
// iOS
- (void)setRenderScale:(float)scale;
```

#### maxDisk

对于缓存到磁盘的文件，当时间久的时候，可能会慢慢增加，我们增加了一个设置maxDisk的接口。

当每次缓存达到这个阈值的时候，我们会按文件的使用时间排序，一次性删除40%的缓存文件。

```java
// Android
public static void SetMaxDiskCache(long maxDiskCache);
// iOS
+ (void)SetMaxDiskSize:(NSUInteger)size;
```

#### 资源设置

我们有两种设置资源的方式，setPath和setComposition。

这里如果不需要修改原始PAG文件的时候，**我们强烈推荐使用setPath来送入数据**。

通过setPath方式来设置资源的，我们仅仅在第一次第一遍绘制的时候需要GPU和PAG相关的资源，用完以后马上就会释放。这种情况可以带来比较显著的内存优化。

当通过setComposition设置资源的时候，当Composition对象不是直接通过PAFile.load生成的，或者Composition对象有任何修改的时候。 在PAGImageView detach的时候，我们会自动清理掉磁盘缓存。

比如PAGImageView对应的PAG，每次都是仅仅修改某个图层的文字，哪怕每次都是一样的文字，这种情况也不会做跨越View生命周期的磁盘缓存。因为我们无法把这些修改用唯一固定的key做映射，所以我们在View detach的时候会做磁盘清理
