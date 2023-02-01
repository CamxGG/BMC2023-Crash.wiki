
***
01.02 01:14:16 [Multicraft] Loading server properties
01.02 01:14:16 [Multicraft] Starting server!
01.02 01:14:16 [Multicraft] Loaded config for "(Fabric) Better MC - BMC1 (1.19.2 - v14)"
01.02 01:14:19 [Multicraft] JAR file not found, copying from global JAR directory
01.02 01:14:19 [Multicraft] Failed to copy jarfile from global JAR directory
01.02 01:14:20 [Multicraft] Updating eula.txt file
01.02 01:14:21 [Server] INFO Starting net.fabricmc.loader.impl.game.minecraft.BundlerClassPathCapture
01.02 01:14:22 [Server] main/INFO Loading Minecraft 1.19.2 with Fabric Loader 0.14.12
01.02 01:14:22 [Server] ForkJoinPool-1-worker-9/WARN The mod "dungeons_arise" contains invalid entries in its mod json:
01.02 01:14:22 [Server] INFO - Unsupported root entry "credits" at line 12 column 12
01.02 01:14:23 [Server] ForkJoinPool-1-worker-10/WARN Mod com_github_jctools_jctools_jctools-core uses the version v4.0.1 which isn't compatible with Loader's extended semantic version format (Could not parse version number component 'v4'!), SemVer is recommended for reliably evaluating dependencies and prioritizing newer version
01.02 01:14:23 [Server] ForkJoinPool-1-worker-10/WARN The mod "thonkutil-customization-v1" contains invalid entries in its mod json:
01.02 01:14:23 [Server] INFO - Unsupported root entry "disabled:mixins" at line 11 column 20
01.02 01:14:23 [Server] ForkJoinPool-1-worker-7/WARN Mod netherdepthsupgrade uses the version fabric-2.0.3 which isn't compatible with Loader's extended semantic version format (Could not parse version number component 'fabric'!), SemVer is recommended for reliably evaluating dependencies and prioritizing newer version
01.02 01:14:23 [Server] main/ERROR Incompatible mod set!
01.02 01:14:23 [Server] INFO net.fabricmc.loader.impl.FormattedException: net.fabricmc.loader.impl.discovery.ModResolutionException: Mod discovery failed!
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.FabricLoaderImpl.load(FabricLoaderImpl.java:192) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.launch.knot.Knot.init(Knot.java:148) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:68) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.launch.knot.KnotServer.main(KnotServer.java:23) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.launch.server.FabricServerLauncher.main(FabricServerLauncher.java:69) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.installer.ServerLauncher.main(ServerLauncher.java:69) [fabric-server-launcher.jar:0.11.1]
01.02 01:14:23 [Server] INFO Caused by: net.fabricmc.loader.impl.discovery.ModResolutionException: Mod discovery failed!
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer.lambda$discoverMods$1(ModDiscoverer.java:146) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.util.ExceptionUtil.gatherExceptions(ExceptionUtil.java:33) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer.discoverMods(ModDiscoverer.java:146) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.FabricLoaderImpl.setup(FabricLoaderImpl.java:210) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.FabricLoaderImpl.load(FabricLoaderImpl.java:187) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	... 5 more
01.02 01:14:23 [Server] INFO 	Suppressed: java.lang.RuntimeException: java.lang.RuntimeException: Error analyzing [/mods/TradingPost-v4.2.0-1.19.2-Fabric.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method) ~[?:?]
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:77) ~[?:?]
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.lang.reflect.Constructor.newInstanceWithCaller(Constructor.java:499) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.lang.reflect.Constructor.newInstance(Constructor.java:480) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.getThrowableException(ForkJoinTask.java:562) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.reportExecutionException(ForkJoinTask.java:604) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.get(ForkJoinTask.java:981) ~[?:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer.discoverMods(ModDiscoverer.java:143) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.FabricLoaderImpl.setup(FabricLoaderImpl.java:210) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.FabricLoaderImpl.load(FabricLoaderImpl.java:187) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.Knot.init(Knot.java:148) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:68) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.KnotServer.main(KnotServer.java:23) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.server.FabricServerLauncher.main(FabricServerLauncher.java:69) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.installer.ServerLauncher.main(ServerLauncher.java:69) [fabric-server-launcher.jar:0.11.1]
01.02 01:14:23 [Server] INFO 	Caused by: java.lang.RuntimeException: Error analyzing [/mods/TradingPost-v4.2.0-1.19.2-Fabric.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:263) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:23 [Server] INFO 	Caused by: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.zerror(ZipFile.java:1598) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.findEND(ZipFile.java:1382) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.initCEN(ZipFile.java:1477) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.<init>(ZipFile.java:1315) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.get(ZipFile.java:1277) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$CleanableResource.<init>(ZipFile.java:709) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:243) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:172) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:186) ~[?:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.computeJarFile(ModDiscoverer.java:284) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:253) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:23 [Server] INFO 	Suppressed: java.lang.RuntimeException: java.lang.RuntimeException: Error analyzing [/mods/BetterTridents-v4.0.2-1.19.2-Fabric.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method) ~[?:?]
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:77) ~[?:?]
01.02 01:14:23 [Server] INFO 		at jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.lang.reflect.Constructor.newInstanceWithCaller(Constructor.java:499) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.lang.reflect.Constructor.newInstance(Constructor.java:480) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.getThrowableException(ForkJoinTask.java:562) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.reportExecutionException(ForkJoinTask.java:604) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.get(ForkJoinTask.java:981) ~[?:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer.discoverMods(ModDiscoverer.java:143) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.FabricLoaderImpl.setup(FabricLoaderImpl.java:210) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.FabricLoaderImpl.load(FabricLoaderImpl.java:187) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.Knot.init(Knot.java:148) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:68) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.knot.KnotServer.main(KnotServer.java:23) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.launch.server.FabricServerLauncher.main(FabricServerLauncher.java:69) [fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.installer.ServerLauncher.main(ServerLauncher.java:69) [fabric-server-launcher.jar:0.11.1]
01.02 01:14:23 [Server] INFO 	Caused by: java.lang.RuntimeException: Error analyzing [/mods/BetterTridents-v4.0.2-1.19.2-Fabric.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:263) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:23 [Server] INFO 	Caused by: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.zerror(ZipFile.java:1598) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.findEND(ZipFile.java:1382) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.initCEN(ZipFile.java:1477) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.<init>(ZipFile.java:1315) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$Source.get(ZipFile.java:1277) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile$CleanableResource.<init>(ZipFile.java:709) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:243) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:172) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.zip.ZipFile.<init>(ZipFile.java:186) ~[?:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.computeJarFile(ModDiscoverer.java:284) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:253) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 		at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:23 [Server] INFO Caused by: java.lang.RuntimeException: java.lang.RuntimeException: Error analyzing [/mods/plushie-mod-1.2.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 	at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method) ~[?:?]
01.02 01:14:23 [Server] INFO 	at jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:77) ~[?:?]
01.02 01:14:23 [Server] INFO 	at jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.lang.reflect.Constructor.newInstanceWithCaller(Constructor.java:499) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.lang.reflect.Constructor.newInstance(Constructor.java:480) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinTask.getThrowableException(ForkJoinTask.java:562) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinTask.reportExecutionException(ForkJoinTask.java:604) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinTask.get(ForkJoinTask.java:981) ~[?:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer.discoverMods(ModDiscoverer.java:143) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.FabricLoaderImpl.setup(FabricLoaderImpl.java:210) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.FabricLoaderImpl.load(FabricLoaderImpl.java:187) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	... 5 more
01.02 01:14:23 [Server] INFO Caused by: java.lang.RuntimeException: Error analyzing [/mods/plushie-mod-1.2.jar]: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:263) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:23 [Server] INFO Caused by: java.util.zip.ZipException: zip file is empty
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$Source.zerror(ZipFile.java:1598) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$Source.findEND(ZipFile.java:1382) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$Source.initCEN(ZipFile.java:1477) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$Source.<init>(ZipFile.java:1315) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$Source.get(ZipFile.java:1277) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile$CleanableResource.<init>(ZipFile.java:709) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile.<init>(ZipFile.java:243) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile.<init>(ZipFile.java:172) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.zip.ZipFile.<init>(ZipFile.java:186) ~[?:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.computeJarFile(ModDiscoverer.java:284) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:253) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at net.fabricmc.loader.impl.discovery.ModDiscoverer$ModScanTask.compute(ModDiscoverer.java:212) ~[fabric-loader-0.14.12.jar:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.RecursiveTask.exec(RecursiveTask.java:100) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:373) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1182) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool.scan(ForkJoinPool.java:1655) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:1622) ~[?:?]
01.02 01:14:23 [Server] INFO 	at java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:165) ~[?:?]
01.02 01:14:24 [Multicraft] Server shut down (starting)
01.02 01:14:24 [Multicraft] Restarting crashed server in 10 seconds
01.02 01:14:24 [Multicraft] Looks like a crash, check the server console. Return value: 1
01.02 01:14:24 [Multicraft] Server stopped
01.02 01:14:27 [Multicraft] Received stop command
01.02 01:14:27 [Multicraft] Server stopped