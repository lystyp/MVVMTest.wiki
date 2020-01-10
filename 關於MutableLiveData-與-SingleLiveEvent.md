MutableLiveData 的onChange會在data改變的時候觸發，

onChange何時會觸發呢?
MutableLiveData 在初始化的時候就會記錄目前的版本mVersion 是start version，
每改變一次值 mVersion +1(包含初始化個時候順便給值或是call setValue)，
有個地方是判斷mLastVersion如果比mVersion 小，就call onChange通知其他人，

然後我註冊一個Observer callback到MutableLiveData ，Observer 初始化的時候會記錄他有一個mLastVersion 是start version，
這個就是用來判斷onChange用的，每次MutableLiveData 只要有值改變，他就會去把他身上被註冊的所有callback都叫來，然後一個一個比對他們的
mLastVersion，如果mLastVersion < mVersion ，Observer 的onChange就會被call，接著再mLastVersion = mVersion 

另外，註冊Observer 的時候就會先比對一次:
    有人註冊Callback了，那mLastVersion 有沒有比 mVersion小?onChange就會被call，接著再mLastVersion = mVersion 
    還有更複雜的規則啦，但基本就是會有這個
    這樣會造成一個問題是，我如果在setValue之後才註冊callback，或者是螢幕翻轉(Avtivity會重新create就會重新註冊callback)，
    都會在意料之外的情況下又收到callback

有人建議解法用 SingleLiveEvent，但她還是會有問題在於這個SingleLiveEvent如果我註冊很多個callback，他只會發改變給一個callback，
簡單來講也就是說，

把MutableLiveData 改成SingleLiveEvent，基本原理都差不多，最主要只是差在
    MutableLiveData 的mVersion 是自己記，而mLastVersion是Observer記
    SingleLiveEvent則是mVersion跟mLastVersion都是自己記，他就不會去管被註冊的幾個callback，反正只要值改變，
    我就改變mVersion，然後去比對mLastVersion，如果不一樣就送一次callback，接者改變mLastVersio，這樣就只會送一次了~

SingleLiveEvent還是會有一些問題，應該有其他解法比較好
https://juejin.im/post/5bfb4d97f265da6130748b5f