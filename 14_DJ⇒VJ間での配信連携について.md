# VJを介した配信での活用

ViXtRiA-Systemでは2023年6月より、DJ-VJ間の配信専用プロファイルの提供を始めました。<br>
これにより、DJ⇒VJ間をMPEG4+LPCM(2ch)で通信することにより、<br>
DJからVJつなぐ際に、一切劣化のない*無損失での音声伝送*が出来るようになりました。<br>
<br>
現在ではDJ A/B/Cの計3名が同時に配信できるようになっています。<br>
DJがOBSから配信するにあたって選択するプロファイル名と、<br>
VJさんが受信する際に必要となる、各プロファイルと紐づくRTSPソースのURIは以下の構成です。<br>
============================================================<br>
DJ Aさん<br>
　DJが選択するプロファイル：ViXtRiASystem_To_VJ_A_48k<br>
　VJが受信に使うRTSPソース：rtsp://vrc-spa-adk.v4.softether.net:8555/tovja<br>
<br>
DJ Bさん<br>
　DJが選択するプロファイル：ViXtRiASystem_To_VJ_B_48k<br>
　VJが受信に使うRTSPソース：rtsp://vrc-spa-adk.v4.softether.net:8555/tovjb<br>
<br>
DJ Cさん<br>
　DJが選択するプロファイル：ViXtRiASystem_To_VJ_C_48k<br>
　VJが受信に使うRTSPソース：rtsp://vrc-spa-adk.v4.softether.net:8555/tovjc<br>
============================================================<br>
<br>
<br>
イベントの規模次第では、DJの配信をVJが受信し、<br>
VJが映像を合わせてからワールドへ配信することも少なくないかと思います。<br>
<br>
この際、OBSからの配信において一般的に使われているRTMP(H.264+AAC)を用いると<br>
DJからのOBS配信の時点で非可逆圧縮が行われ、音質低下を避けられません。<br>
この音質低下を改善する手段の一つとして活用できるようになります。<br>
<br>