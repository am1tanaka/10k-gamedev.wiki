http://bam-system.ddo.jp/wordpress/ura/2016/02/04/apticron%E3%81%AE%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%A2%E3%82%A6%E3%83%88%E3%82%92%E9%98%B2%E3%81%90/

タイムアウトが原因らしいのは確認していて、こちらに対策があったのでスクリプトに組み込み。

```
echo 'Acquire::Queue-Mode "access";' | sudo tee /etc/apt/apt.conf.d/75download
```
