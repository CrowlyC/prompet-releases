# Prompet — releases

AI 데스크톱 동반자 **Prompet**의 배포 파일만 두는 곳이에요. (코드는 여기 없어요.)
AIのデスクトップ相棒 **Prompet** の配布ファイル置き場です。(コードはありません)
Release downloads for **Prompet**, an AI desktop buddy. (No source code here.)

## Windows

- 최신 판 / 最新版 / Latest: [`windows/`](windows/) 폴더의 가장 높은 번호 zip
- 설치: zip을 풀고 `Install.cmd` 더블클릭 → 안내는 zip 안 `README-ko.txt` / `README-ja.txt`
- 한 번 설치하면 펫이 하루에 한 번 새 판을 확인하고, 메뉴 **⬆ 업데이트**로 바꿀 수 있어요.
  一度インストールすると、ペットが1日1回新しいバージョンを確認し、メニューの **⬆ アップデート** で更新できます。

## latest.json

펫이 새 판을 확인할 때 읽는 파일이에요 (판 번호, 받을 주소, sha256 지문, 크기, 설명).
ペットがアップデートを確認するときに読むファイルです。 / The file the pet reads to check for updates.

확인할 때 GitHub에 PC의 인터넷 주소(IP)만 남고, 다른 정보는 보내지 않아요.
確認時に GitHub に残るのは IP アドレスだけで、ほかの情報は送りません。 / Only your IP address reaches GitHub; nothing else is sent.
