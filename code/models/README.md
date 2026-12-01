# models/ — bobot model terlatih yang dipakai di paper

| File | Dipakai untuk |
|---|---|
| `stgcn_aktivitas_final.pt` | Pose (ST-GCN), program real-time (**terpilih**) |
| `langkah_tcn_gabung.pt` | Langkah dan jarak (TCN dilatih ulang, data ±9 dan ±13 fps; **terpilih**) |
| `hoi_mgru.pt` | Tahap interaksi tangan–benda (MGRU; **terpilih**) |
| `langkah_tcn.pt` | Langkah: TCN awal (hanya data ±9 fps), pembanding |
| `langkah_lstm.pt` | Langkah: BiLSTM, pembanding |
| `hoi_lstm.pt` | HOI: LSTM, pembanding |
