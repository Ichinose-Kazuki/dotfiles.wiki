- home.activation
  - activation の段階: https://scrapbox.io/mrsekut-p/lib.hm.dag
    - 定義があちこちに散らばっている: https://github.com/search?q=repo%3Anix-community%2Fhome-manager+hm.dag.entryAfter&type=code
    - こんなログが出てきた。自作のやつも混じっている
      ```
      10月 29 01:45:16 x1carbon hm-activate-kazuki[328975]: Home Managerの有効化を開始しました
      10月 29 01:45:16 x1carbon hm-activate-kazuki[328975]: checkFilesChanged を有効化しています
      10月 29 01:45:16 x1carbon hm-activate-kazuki[328975]: checkKittyTheme を有効化しています
      10月 29 01:45:16 x1carbon hm-activate-kazuki[328975]: checkLinkTargets を有効化しています
      10月 29 01:45:16 x1carbon hm-activate-kazuki[328975]: writeBoundary を有効化しています
      10月 29 01:45:17 x1carbon hm-activate-kazuki[328975]: copySshConfig を有効化しています
      10月 29 01:45:17 x1carbon hm-activate-kazuki[329086]: install: cannot stat 'Include': No such file or directory
      ```