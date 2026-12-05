# imchips · 통합 개발기 / Integrated history / 統合開発記録

## S01 · 2026-11-08 UTC
### ko
처음 README만 있던 저장소에서 순수 정적 이미지 작업실로 출발했다. HTML, CSS, Vanilla JS, PWA를 도입한 초기 제품은 별도 서버나 설치 없이 파일을 선택해 처리하도록 설계됐다. [E01] [E02]
### en
The project began with a README and grew into a static image workspace. The first implementation used HTML, CSS, vanilla JS and a PWA, allowing users to select and process files without a dedicated server or installation. [E01] [E02]
### ja
README だけのリポジトリから静的な画像作業ツールへ発展した。初期実装は HTML、CSS、Vanilla JS、PWA を採用し、専用サーバーやインストールなしでファイルを選択して処理する設計だった。 [E01] [E02]

## S02 · Image processing
### ko
File API와 createImageBitmap(기능 부재 시 Image)을 통해 원본을 읽고 Canvas 2D로 크기, 회전, 반전, 흑백을 처리한다. toBlob의 MIME 일치 여부를 확인하며 JPEG에는 흰 배경을 채운다. 16384 px 상한과 100000000 픽셀 결과 제한은 코드에 있지만, 디코딩 메모리 상한이나 실제 브라우저별 최대 크기를 보장하지 않는다. [E02] [E06]
### en
File API and createImageBitmap (Image when unavailable) decode the source; Canvas 2D handles resizing, rotation, flipping and grayscale. The code checks the MIME returned by toBlob and fills a white JPEG background. Its 16384 px dimension cap and 100000000-pixel output guard do not guarantee a decoding memory limit or browser-specific maximum size. [E02] [E06]
### ja
File API と createImageBitmap（機能がない場合は Image）で原画像を読み込み、Canvas 2D でサイズ変更、回転、反転、グレースケール化を行う。toBlob の MIME を確認し、JPEG の背景を白で塗る。16384 px の寸法上限と 100000000 ピクセルの出力制限は、デコード時のメモリ上限やブラウザーごとの最大サイズを保証しない。 [E02] [E06]

## S03 · Batch workflow and design
### ko
대기열, 선택 이미지 미리보기, px·퍼센트 모드, 비율 잠금, 품질 및 출력 형식이 한 편집 화면에 있다. 비율 잠금 px 모드는 선택 이미지 기준 배율을 전체 대기열에 적용하며, 미리보기는 변환 결과가 아닌 원본이다. 파일명 충돌은 번호로 구분한다. 밝은 배경, 파란 강조색, 반응형 그리드와 키보드 파일 선택을 코드에서 확인했으나 실제 화면과 접근성 감사는 별도 검증 대상이다. [E02] [E06]
### en
The editor combines a queue, source preview, px and percentage modes, aspect lock, quality and output format. Locked px mode applies the selected image's scale to the queue; the preview is the source, not the transformed result. Filename collisions receive numeric suffixes. The code shows a light background, blue accent, responsive grid and keyboard file selection; rendered screens and accessibility require separate validation. [E02] [E06]
### ja
編集画面にキュー、原画像プレビュー、px・パーセントモード、比率固定、品質と出力形式を集約した。比率固定の px モードは選択画像の倍率をキュー全体に適用し、プレビューは変換結果ではなく原画像を表示する。同名ファイルは番号で区別する。明るい背景、青のアクセント、レスポンシブグリッド、キーボードでのファイル選択をコードで確認したが、実画面とアクセシビリティは別途検証が必要である。 [E02] [E06]

## S04 · Recovery and network boundary
### ko
초기 ZIP 코드의 잘못된 integrity 속성을 제거한 실제 diff가 있다. JSZip 3.10.1은 다중 파일 출력에서 CDN으로 지연 로드된다. 이미지 바이트를 업로드하는 코드 경로는 확인한 변환 코드에서 발견되지 않았지만, CDN 요청과 외부 스크립트 신뢰 위험은 남는다. 실패한 ZIP 로딩 promise가 유지되는 점도 재시도 UX의 개선 대상이다. [E03] [E06]
### en
An actual patch removed the incorrect integrity attribute from the initial ZIP loader. JSZip 3.10.1 is loaded on demand from a CDN for multi-file export. No image-byte upload path was found in the reviewed conversion code, but the CDN request and external script trust risk remain. A cached rejected ZIP-loading promise is also a retry UX improvement opportunity. [E03] [E06]
### ja
初期 ZIP ローダーの誤った integrity 属性を削除した実際の差分がある。複数ファイルの出力時に JSZip 3.10.1 を CDN から遅延読み込みする。確認した変換コードに画像バイトをアップロードする経路は見つからなかったが、CDN リクエストと外部スクリプトへの信頼リスクは残る。失敗した ZIP 読み込みの promise が保持される点も再試行 UX の改善課題である。 [E03] [E06]

## S05 · Operations and maintenance
### ko
배포 설명을 README에 추가한 뒤 Apache-2.0 라이선스, Rheehose 저작권, JSZip 고지, 기여 및 보안 문서, 정적 검사기를 정비했다. 마지막 수정은 URL pathname 대신 fileURLToPath를 사용하여 Windows와 POSIX에서 구문 검사 경로를 처리한다. 배포 기록은 당시 문서의 주장으로 구분하며 이번에 운영 배포를 재검증하지 않았다. [E04] [E05] [E06]
### en
After adding deployment documentation to the README, the repository adopted Apache-2.0, Rheehose copyright attribution, JSZip notices, contribution and security documents, and a static checker. The final fix uses fileURLToPath instead of URL pathname for syntax-check paths on Windows and POSIX. Deployment records are historical documentation, not a newly verified production deployment. [E04] [E05] [E06]
### ja
README にデプロイ説明を追加した後、Apache-2.0、Rheehose の著作権表示、JSZip の告知、貢献・セキュリティ文書と静的チェッカーを整備した。最後の修正では URL pathname の代わりに fileURLToPath を使い、Windows と POSIX の構文検査パスを処理する。デプロイ記録は当時の文書であり、今回の本番再検証ではない。 [E04] [E05] [E06]

## S06 · Limits and evidence
### ko
확인한 main 역사에는 6개 커밋과 5개 부모 관계가 있으며, 전체 PR·이슈·릴리스 목록 조회 결과는 비어 있었다. 태그 조회 및 전체 Git checkout은 완료되지 않았다. 애니메이션 보존, 목표 KB, 변환 결과 미리보기, 메타데이터 선택 동작, 오프라인 ZIP과 초대형 파일은 검증 또는 개선이 필요하다. 개별 기여자와 AI의 작업 분담은 확인하지 못했다. [E01] [E02] [E03] [E04] [E05] [E06]
### en
The observed main history contains 6 commits and 5 parent edges; the queried PR, issue and release lists were empty. Tag retrieval and a full Git checkout were not completed. Animation preservation, target KB, transformed preview, metadata selection behavior, offline ZIP and very large files require verification or improvement. Individual contributor and AI attribution was not established. [E01] [E02] [E03] [E04] [E05] [E06]
### ja
確認した main の履歴は 6 コミットと 5 親関係であり、取得した PR・issue・release の一覧は空だった。タグの取得と Git の完全なチェックアウトは未完了である。アニメーション保持、目標 KB、変換結果プレビュー、メタデータ選択の動作、オフライン ZIP、巨大ファイルには検証または改善が必要である。個別の貢献者と AI の分担は確認できなかった。 [E01] [E02] [E03] [E04] [E05] [E06]

## Evidence
- E01 https://github.com/hslcrb/imchips/commit/4c7b5b3ea402138a6654b31c47a5bd3688203e83
- E02 https://github.com/hslcrb/imchips/commit/6ff45c33419bb3a6ba5445aeb00c39bd2c7a60c2
- E03 https://github.com/hslcrb/imchips/commit/29aac60114a2b6b7798284d211fbec0bed412141
- E04 https://github.com/hslcrb/imchips/commit/1994d3546399307ecd5315cc751ce11f7d32ca96
- E05 https://github.com/hslcrb/imchips/commit/3ec7653ae62585e6096d54321242ca309596940e
- E06 https://github.com/hslcrb/imchips/commit/5824594abd7d5c6b9b0e03a0f67572763c607ff7
