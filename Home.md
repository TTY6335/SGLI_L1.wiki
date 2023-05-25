Welcome to the SGLI_L1 wiki!  
### [EN](https://github.com/TTY6335/SGLI_L1/wiki/HOME-EN)  

GCOM-C（しきさい）SGLIのL1 hdf5のファイルをgeotiffに変換し、ESPG4326に地図投影するプログラムです。  
python3系とgdalがインストールされている環境であれば動くと思います。

# 使い方  
`python L1.py sgli_l1.h5 output_color.tif`

ほかのバンドのを抜き出したい場合、  
`#RGBの3バンドだけ抽出する`  
	`sgli_bands=['Lt_VN03','Lt_VN05','Lt_VN08']`  

で別のバンドを指定します。  
Lt_VN01~Lt_VN11まで選べます。  

# 位置の検証  
Open Street Mapを使って検証します。  
L1のhdf5のファイルには位置情報も入っており、それを使えば海岸線の位置ずれはあまりないと思います。  
プログラムではgcpを200ピクセルおきにとっていますが、100ピクセルおきに入れることもできます。  
おそらく、gdalwarpコマンドを叩くより多くのGCPを扱える。ただし、処理に時間がかかるようになります。  

![マダガスカル島西部の海岸](https://github.com/TTY6335/SGLI_L1/blob/master/img/madagascar.gif)  
べた塗のものがopen street mapのマダガスカル島です。

# 高速化  
gdalWarpのmultithreadオプションを追加しました。これにより、処理速度が向上します。(コア数が少ないとあまり効果ないかも)

# 関連リンク
[G-Poral](https://gportal.jaxa.jp/gpr/?lang=ja)  
[気候変動観測衛星「しきさい」(GCOM-C) データ利用ハンドブック](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/GCOM-C_SHIKISAI_Data_Users_Handbook_jp.pdf)  
[SGLI レベル1 プロダクト フォーマットガイド](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/SGLI_Level1_Product_Format_Description_jp.pdf)  
L2プロダクトの処理は[こちら](https://github.com/TTY6335/SGLI_L2)