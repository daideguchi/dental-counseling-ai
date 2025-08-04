# 歯科カウンセリング音声記録AIツール - 設計書

## 概要

音声記録から患者・医師特定、SOAP形式変換、レセコン連携までを自動化するシステムの設計。

## アーキテクチャ

```
[音声記録デバイス] → [データ処理エンジン] → [SOAP生成AI] → [レセコン連携]
                           ↓
                    [患者・医師特定ロジック]
                           ↓
                      [データベース]
```

## コンポーネント設計

### 1. 音声データ処理モジュール

**責任**: 異なる形式の音声・テキストデータを統一形式に変換

**入力形式**:
- PLAUD NOTE: TXT, SRT, DOCX, PDF, MP3, WAV, Markdown
- Notta: TXT, DOCX, SRT, PDF, CSV, XLSX, MP3, WAV

**出力形式**:
```json
{
  "recording_id": "rec_20250126_1030",
  "start_time": "2025-01-26T10:30:00Z",
  "end_time": "2025-01-26T11:00:00Z",
  "doctor_id": "D001",
  "transcript": "患者: 右上の奥歯が痛くて...",
  "audio_file_path": "audio/rec_20250126_1030.mp3",
  "speaker_segments": [
    {"speaker": "patient", "text": "右上の奥歯が痛くて", "timestamp": "00:01:30"},
    {"speaker": "doctor", "text": "いつ頃からですか？", "timestamp": "00:01:35"}
  ]
}
```

### 2. 患者・医師特定モジュール

**責任**: 録音データと予約システムデータを照合して患者を特定

**処理ロジック**:
1. 予約CSVから候補を抽出（時間範囲±5分、担当医一致）
2. 複数候補がある場合は最も近い時間の予約を選択
3. 特定できない場合は手動確認フラグを設定

**データマッピング**:
```python
def match_patient_doctor(recording_data, appointments_csv):
    candidates = filter_appointments(
        appointments_csv,
        doctor_id=recording_data['doctor_id'],
        time_range=(recording_data['start_time'], 5)  # ±5分
    )
    return select_best_match(candidates)
```

### 3. SOAP生成AIモジュール

**責任**: 文字起こしテキストからSOAP形式のカルテを生成

**処理フロー**:
1. テキスト前処理（専門用語正規化、話者分離）
2. 情報抽出（主訴、所見、診断、計画）
3. SOAP形式での構造化
4. 医師による確認・修正インターface

**AIプロンプト設計**:
```
以下の歯科カウンセリング記録をSOAP形式に整理してください：

{transcript}

出力形式：
S（主観的情報）: 患者の主訴・症状
O（客観的情報）: 医師の診察所見・検査結果  
A（評価・診断）: 診断名・病状評価
P（計画）: 治療計画・次回予約・指導内容
```

### 4. 非言語情報分析モジュール

**責任**: 音声から感情・声色などの非言語情報を抽出

**抽出項目**:
- 声のトーン（高低）
- 話速
- 感情指標（不安、満足、疑問など）
- 非言語音（ため息、沈黙の長さ）

**実装方式**: AmiVoice ESASのようなAPIを活用

### 5. データベース設計

**主要テーブル**:

```sql
-- カウンセリング記録
CREATE TABLE counseling_sessions (
    id VARCHAR(50) PRIMARY KEY,
    patient_id VARCHAR(20),
    doctor_id VARCHAR(20),
    appointment_id VARCHAR(50),
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    audio_file_path VARCHAR(255),
    transcript TEXT,
    soap_note JSON,
    created_at TIMESTAMP
);

-- 非言語情報
CREATE TABLE voice_analytics (
    session_id VARCHAR(50),
    timestamp_offset INTEGER,
    tone_level FLOAT,
    speech_rate FLOAT,
    emotion_scores JSON,
    non_verbal_events JSON,
    FOREIGN KEY (session_id) REFERENCES counseling_sessions(id)
);

-- 成約結果
CREATE TABLE counseling_outcomes (
    session_id VARCHAR(50),
    outcome_type ENUM('contracted', 'declined', 'pending'),
    contract_amount DECIMAL(10,2),
    follow_up_scheduled BOOLEAN,
    notes TEXT,
    FOREIGN KEY (session_id) REFERENCES counseling_sessions(id)
);
```

## インターフェース設計

### Web UI
- 録音開始/停止ボタン
- SOAP確認・編集画面
- 分析ダッシュボード

### API設計
```
POST /api/sessions/start
POST /api/sessions/stop/{session_id}
GET /api/sessions/{session_id}/soap
PUT /api/sessions/{session_id}/soap
POST /api/sessions/{session_id}/submit-to-rececon
```

## エラーハンドリング

1. **患者特定失敗**: 手動確認フローに移行
2. **音声認識エラー**: 元音声ファイルを保持し、再処理可能に
3. **SOAP生成失敗**: デフォルトテンプレートで代替
4. **レセコン連携エラー**: 手動コピー&ペースト用の出力を提供

## テスト戦略

1. **単体テスト**: 各モジュールの機能テスト
2. **統合テスト**: データフロー全体のテスト
3. **ユーザビリティテスト**: 実際の歯科医師による操作テスト
4. **パフォーマンステスト**: 大量データ処理時の性能テスト