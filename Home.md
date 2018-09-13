/**
 * 扫描设备自动连接
 *
 * @param timeout          超时时间，扫描不到自动停止
 * @param mScanInterceptor 扫描到的设备判断是否符合条件，自动连接
 */
public void scanAndConnect(long timeout, ScanInterceptor mScanInterceptor) 

默认实现了通过名字判断是否匹配NameInterceptor与MAC地址是否匹配的AddrInterceptor，也可根据自己的实际情况实现ScanInterceptor来快速扫描到自动连接设备。