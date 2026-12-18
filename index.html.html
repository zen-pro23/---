<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="トトロの森帳" />
  <meta name="theme-color" content="#065f46" />
  <title>トトロの森 調査・パトロール管理アプリ</title>

  <!-- オフライン対応用 Service Worker 登録（1ファイル完結型） -->
  <script>
    (function() {
      if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost')) {
        const swCode = `
          const CACHE_NAME = 'totoro-forest-app-v3';
          const CDN_URLS = [
            'https://cdn.tailwindcss.com',
            'https://unpkg.com/react@18/umd/react.production.min.js',
            'https://unpkg.com/react-dom@18/umd/react-dom.production.min.js',
            'https://unpkg.com/@babel/standalone/babel.min.js'
          ];

          self.addEventListener('install', (event) => {
            self.skipWaiting();
            event.waitUntil(
              caches.open(CACHE_NAME).then((cache) => {
                return Promise.allSettled(
                  CDN_URLS.map(url => fetch(url).then(res => cache.put(url, res)))
                );
              })
            );
          });

          self.addEventListener('activate', (event) => {
            event.waitUntil(self.clients.claim());
          });

          self.addEventListener('fetch', (event) => {
            const req = event.request;
            if (req.url.includes('script.google.com') || req.url.includes('script.googleusercontent.com') || req.method !== 'GET') {
              return;
            }
            event.respondWith(
              fetch(req)
                .then((res) => {
                  const resClone = res.clone();
                  caches.open(CACHE_NAME).then((cache) => cache.put(req, resClone));
                  return res;
                })
                .catch(() => caches.match(req))
            );
          });
        `;
        try {
          const blob = new Blob([swCode], { type: 'application/javascript' });
          const swUrl = URL.createObjectURL(blob);
          navigator.serviceWorker.register(swUrl).catch(() => {});
        } catch (e) {}
      }
    })();
  </script>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- React & ReactDOM -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <!-- Babel (JSX変換用) -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    body {
      font-family: 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', 'Meiryo', sans-serif;
      background-color: #f4f8f5;
      color: #1f2937;
    }
    button, select, input, textarea {
      -webkit-tap-highlight-color: transparent;
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useCallback } = React;

    // 連携先 Google Apps Script URL
    const GAS_WEB_APP_URL = "https://script.google.com/macros/s/AKfycbzaYRYlfc6qMf2e7yQWVkeYkkB4ISgg90tF9jbBmGzI1GcDp_9PnRsnKj_tHZor8Ec/exec";

    // Safari完全対応：JSONP通信ヘルパー（CORS・リダイレクトブロックを完全回避）
    const callGasJsonp = (payloadObj = null) => {
      return new Promise((resolve, reject) => {
        const callbackName = 'gasCallback_' + Date.now() + '_' + Math.floor(Math.random() * 100000);
        const script = document.createElement('script');
        let timer = null;

        const cleanup = () => {
          if (timer) clearTimeout(timer);
          if (script.parentNode) script.parentNode.removeChild(script);
          try {
            delete window[callbackName];
          } catch (e) {
            window[callbackName] = undefined;
          }
        };

        window[callbackName] = (data) => {
          cleanup();
          resolve(data);
        };

        timer = setTimeout(() => {
          cleanup();
          reject(new Error('通信タイムアウト'));
        }, 15000);

        let url = `${GAS_WEB_APP_URL}?callback=${callbackName}&_t=${Date.now()}`;
        if (payloadObj) {
          url += `&payload=${encodeURIComponent(JSON.stringify(payloadObj))}`;
        }

        script.src = url;
        script.onerror = () => {
          cleanup();
          reject(new Error('通信エラー'));
        };
        document.body.appendChild(script);
      });
    };

    // 初期サンプルデータ（調査記録）
    const INITIAL_SURVEYS = [
      {
        id: 's1',
        forestNo: 51,
        date: '2026-11-15',
        quadrat: '第1区',
        species: 'コナラ',
        dbh: 28.5,
        height: 14.2,
        lightLevel: '普通',
        lux: 1800,
        memo: '林床にアズマネザサがやや多い。ドングリの落下を確認。'
      },
      {
        id: 's2',
        forestNo: 56,
        date: '2026-11-20',
        quadrat: '第2区',
        species: 'クヌギ',
        dbh: 34.0,
        height: 16.5,
        lightLevel: '暗い',
        lux: 650,
        memo: '高木の枝葉が重なり合い、林内がかなり暗い。下草が少ない。'
      },
      {
        id: 's3',
        forestNo: 61,
        date: '2026-11-28',
        quadrat: '第1区',
        species: 'コナラ',
        dbh: 22.0,
        height: 12.0,
        lightLevel: '明るい',
        lux: 4200,
        memo: '昨年萌芽更新（伐採）したエリアの隣。陽当たりが良く野草が豊富。'
      },
      {
        id: 's4',
        forestNo: 56,
        date: '2026-12-01',
        quadrat: '第3区',
        species: 'アカマツ',
        dbh: 31.2,
        height: 15.8,
        lightLevel: '暗い',
        lux: 720,
        memo: '常緑樹（ヒサカキなど）が繁茂しており、光が遮られている。'
      }
    ];

    // 初期サンプルデータ（パトロール報告）
    const INITIAL_PATROLS = [
      {
        id: 'p1',
        forestNo: 51,
        date: '2026-11-18',
        issueType: '倒木',
        severity: '高',
        location: '北側入り口から20m進んだ散策路脇',
        memo: '強風の影響か、直径15cmほどのコナラの枯れ枝が通路にかかっている。',
        status: '未対応'
      },
      {
        id: 'p2',
        forestNo: 56,
        date: '2026-11-22',
        issueType: '木の病気・ナラ枯れ',
        severity: '高',
        location: '中央の境界杭付近',
        memo: '幹の根元に大量のフラス（木くず）を確認。カシノナガキクイムシの被害の疑い。',
        status: '対応中'
      },
      {
        id: 'p3',
        forestNo: 61,
        date: '2026-11-29',
        issueType: '不法投棄',
        severity: '中',
        location: '南側道路沿いのフェンス際',
        memo: '空き缶とコンビニのゴミ袋が2つ捨てられていた。次回活動日に回収予定。',
        status: '未対応'
      },
      {
        id: 'p4',
        forestNo: 51,
        date: '2026-11-10',
        issueType: '外来植物',
        severity: '低',
        location: '東側の日当たりの良い斜面',
        memo: 'セイタカアワダチソウの群落を発見。ボランティア作業で抜き取り済み。',
        status: '完了'
      }
    ];

    const FOREST_NUMBERS = Array.from({ length: 67 }, (_, i) => i + 1);

    const getTodayStr = () => {
      const d = new Date();
      const yyyy = d.getFullYear();
      const mm = String(d.getMonth() + 1).padStart(2, '0');
      const dd = String(d.getDate()).padStart(2, '0');
      return `${yyyy}-${mm}-${dd}`;
    };

    // CSVダウンロード用ユーティリティ（Excel文字化け防止のBOM付きUTF-8）
    const downloadCSV = (filename, headers, rows) => {
      const escapeCell = (val) => {
        if (val === null || val === undefined) return '""';
        const str = String(val).replace(/"/g, '""');
        return `"${str}"`;
      };
      const csvLines = [
        headers.map(escapeCell).join(','),
        ...rows.map(row => row.map(escapeCell).join(','))
      ];
      const csvString = '\uFEFF' + csvLines.join('\r\n');
      const blob = new Blob([csvString], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', filename);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
    };

    function App() {
      const [activeTab, setActiveTab] = useState('survey');
      const [toastMsg, setToastMsg] = useState('');
      const [isOnline, setIsOnline] = useState(navigator.onLine);
      const [syncStatus, setSyncStatus] = useState('idle'); // 'idle' | 'syncing' | 'synced' | 'offline_pending' | 'error'
      const [hasPendingChanges, setHasPendingChanges] = useState(() => {
        return localStorage.getItem('totoro_pending_sync_v3') === 'true';
      });

      // LocalStorageからデータ読み込み
      const [surveys, setSurveys] = useState(() => {
        try {
          const saved = localStorage.getItem('totoro_forest_surveys_v3');
          return saved ? JSON.parse(saved) : INITIAL_SURVEYS;
        } catch (e) {
          return INITIAL_SURVEYS;
        }
      });

      const [patrols, setPatrols] = useState(() => {
        try {
          const saved = localStorage.getItem('totoro_forest_patrols_v3');
          return saved ? JSON.parse(saved) : INITIAL_PATROLS;
        } catch (e) {
          return INITIAL_PATROLS;
        }
      });

      const showToast = (msg) => {
        setToastMsg(msg);
        setTimeout(() => setToastMsg(''), 3200);
      };

      // オンライン/オフライン状態の監視
      useEffect(() => {
        const handleOnline = () => {
          setIsOnline(true);
          showToast('🌐 ネットに接続しました！クラウドと同期します');
        };
        const handleOffline = () => {
          setIsOnline(false);
          showToast('📴 オフラインモード：端末内にデータを保存します');
        };
        window.addEventListener('online', handleOnline);
        window.addEventListener('offline', handleOffline);
        return () => {
          window.removeEventListener('online', handleOnline);
          window.removeEventListener('offline', handleOffline);
        };
      }, []);

      // LocalStorageへ常に自動保存
      useEffect(() => {
        try {
          localStorage.setItem('totoro_forest_surveys_v3', JSON.stringify(surveys));
        } catch (e) {}
      }, [surveys]);

      useEffect(() => {
        try {
          localStorage.setItem('totoro_forest_patrols_v3', JSON.stringify(patrols));
        } catch (e) {}
      }, [patrols]);

      // クラウド（Googleスプレッドシート）へJSONPで確実に送信する関数
      const pushToCloud = useCallback(async (nextSurveys, nextPatrols, silent = false) => {
        if (!navigator.onLine) {
          setHasPendingChanges(true);
          localStorage.setItem('totoro_pending_sync_v3', 'true');
          setSyncStatus('offline_pending');
          return false;
        }
        setSyncStatus('syncing');
        try {
          const res = await callGasJsonp({
            action: 'sync',
            surveys: nextSurveys,
            patrols: nextPatrols
          });
          if (res && res.status === 'ok') {
            setHasPendingChanges(false);
            localStorage.setItem('totoro_pending_sync_v3', 'false');
            setSyncStatus('synced');
            if (!silent) showToast('☁️ スプレッドシートに保存しました！');
            return true;
          } else {
            throw new Error('Invalid response');
          }
        } catch (err) {
          console.error('Sync push error:', err);
          setHasPendingChanges(true);
          localStorage.setItem('totoro_pending_sync_v3', 'true');
          setSyncStatus('error');
          if (!silent) showToast('⚠️ クラウド送信に失敗（端末内には保存済み）');
          return false;
        }
      }, []);

      // クラウド（Googleスプレッドシート）から最新データを読み込む関数
      const pullFromCloud = useCallback(async (silent = false) => {
        if (!navigator.onLine) {
          if (!silent) showToast('📴 オフラインのため端末内のデータを表示しています');
          return;
        }
        // 未送信の変更がある場合は先に送信
        if (localStorage.getItem('totoro_pending_sync_v3') === 'true') {
          const currentS = JSON.parse(localStorage.getItem('totoro_forest_surveys_v3') || '[]');
          const currentP = JSON.parse(localStorage.getItem('totoro_forest_patrols_v3') || '[]');
          await pushToCloud(currentS, currentP, true);
        }

        setSyncStatus('syncing');
        try {
          const data = await callGasJsonp(null);
          if (data && Array.isArray(data.surveys) && Array.isArray(data.patrols)) {
            if (data.surveys.length === 0 && data.patrols.length === 0) {
              // スプレッドシートが空なら初期サンプルデータを登録
              await pushToCloud(INITIAL_SURVEYS, INITIAL_PATROLS, true);
              setSurveys(INITIAL_SURVEYS);
              setPatrols(INITIAL_PATROLS);
            } else {
              setSurveys(data.surveys);
              setPatrols(data.patrols);
              setSyncStatus('synced');
              if (!silent) showToast('☁️ スプレッドシートから最新データを読み込みました！');
            }
          }
        } catch (err) {
          console.error('Sync pull error:', err);
          setSyncStatus('error');
          if (!silent) showToast('⚠️ 読み込みエラー（端末内のデータを表示中）');
        }
      }, [pushToCloud]);

      // 起動時に自動でクラウドと同期
      useEffect(() => {
        pullFromCloud(true);
      }, [pullFromCloud]);

      // オンライン復帰時に未送信データがあれば自動送信
      useEffect(() => {
        if (isOnline && hasPendingChanges) {
          pushToCloud(surveys, patrols, false);
        }
      }, [isOnline, hasPendingChanges, surveys, patrols, pushToCloud]);

      // --- 1. 調査記録フォームの状態 ---
      const [sForestNo, setSForestNo] = useState(51);
      const [sDate, setSDate] = useState(getTodayStr());
      const [sQuadrat, setSQuadrat] = useState('第1区');
      const [sSpecies, setSSpecies] = useState('コナラ');
      const [sDbh, setSDbh] = useState('');
      const [sHeight, setSHeight] = useState('');
      const [sLightLevel, setSLightLevel] = useState('普通');
      const [sLux, setSLux] = useState('');
      const [sMemo, setSMemo] = useState('');
      const [sFilterForest, setSFilterForest] = useState('all');

      const handleAddSurvey = async (e) => {
        e.preventDefault();
        if (!sDbh || !sHeight) {
          alert('「幹の太さ」と「樹高」を入力してください。');
          return;
        }
        const newRecord = {
          id: 's_' + Date.now(),
          forestNo: Number(sForestNo),
          date: sDate,
          quadrat: sQuadrat,
          species: sSpecies,
          dbh: parseFloat(sDbh),
          height: parseFloat(sHeight),
          lightLevel: sLightLevel,
          lux: sLux ? parseInt(sLux, 10) : null,
          memo: sMemo.trim()
        };
        const updated = [newRecord, ...surveys];
        setSurveys(updated);
        setSDbh('');
        setSHeight('');
        setSLux('');
        setSMemo('');
        showToast(`トトロの森 ${sForestNo}号地の調査記録を保存中...`);
        await pushToCloud(updated, patrols, false);
      };

      const handleDeleteSurvey = async (id) => {
        if (window.confirm('この調査記録を削除してもよろしいですか？')) {
          const updated = surveys.filter(item => item.id !== id);
          setSurveys(updated);
          showToast('調査記録を削除しました');
          await pushToCloud(updated, patrols, true);
        }
      };

      const handleExportSurveysCSV = () => {
        const headers = ['森番号', '調査日', '方形区', '主な樹種', '幹の太さ(cm)', '樹高(m)', '明るさ判定', '照度(lx)', '下層植生・メモ'];
        const rows = surveys.map(s => [
          `${s.forestNo}号地`,
          s.date,
          s.quadrat,
          s.species,
          s.dbh,
          s.height,
          s.lightLevel,
          s.lux !== null ? s.lux : '',
          s.memo
        ]);
        downloadCSV(`トトロの森_調査記録_${getTodayStr()}.csv`, headers, rows);
        showToast('調査記録のCSVファイルをダウンロードしました！');
      };

      // --- 2. パトロール報告フォームの状態 ---
      const [pForestNo, setPForestNo] = useState(51);
      const [pIssueType, setPIssueType] = useState('倒木');
      const [pSeverity, setPSeverity] = useState('中');
      const [pLocation, setPLocation] = useState('');
      const [pMemo, setPMemo] = useState('');
      const [pFilterStatus, setPFilterStatus] = useState('all');

      const handleAddPatrol = async (e) => {
        e.preventDefault();
        if (!pLocation.trim() && !pMemo.trim()) {
          alert('「場所の目安」または「状況メモ」を入力してください。');
          return;
        }
        const newReport = {
          id: 'p_' + Date.now(),
          forestNo: Number(pForestNo),
          date: getTodayStr(),
          issueType: pIssueType,
          severity: pSeverity,
          location: pLocation.trim() || '未指定',
          memo: pMemo.trim(),
          status: '未対応'
        };
        const updated = [newReport, ...patrols];
        setPatrols(updated);
        setPLocation('');
        setPMemo('');
        showToast(`トトロの森 ${pForestNo}号地のパトロール報告を登録中...`);
        await pushToCloud(surveys, updated, false);
      };

      const handleChangePatrolStatus = async (id, newStatus) => {
        const updated = patrols.map(p => p.id === id ? { ...p, status: newStatus } : p);
        setPatrols(updated);
        showToast(`ステータスを「${newStatus}」に変更しました`);
        await pushToCloud(surveys, updated, true);
      };

      const handleDeletePatrol = async (id) => {
        if (window.confirm('このパトロール報告を削除してもよろしいですか？')) {
          const updated = patrols.filter(item => item.id !== id);
          setPatrols(updated);
          showToast('パトロール報告を削除しました');
          await pushToCloud(surveys, updated, true);
        }
      };

      const handleExportPatrolsCSV = () => {
        const headers = ['森番号', '報告日', '異常の種類', '重要度', 'ステータス', '場所の目安', '状況メモ'];
        const rows = patrols.map(p => [
          `${p.forestNo}号地`,
          p.date,
          p.issueType,
          p.severity,
          p.status,
          p.location,
          p.memo
        ]);
        downloadCSV(`トトロの森_パトロール報告_${getTodayStr()}.csv`, headers, rows);
        showToast('パトロール報告のCSVファイルをダウンロードしました！');
      };

      const handleResetSampleData = async () => {
        if (window.confirm('現在のデータを消去して、最初のサンプルデータに戻しますか？（スプレッドシートも上書きされます）')) {
          setSurveys(INITIAL_SURVEYS);
          setPatrols(INITIAL_PATROLS);
          showToast('サンプルデータにリセット中...');
          await pushToCloud(INITIAL_SURVEYS, INITIAL_PATROLS, false);
        }
      };

      // --- 3. データ比較・分析の集計ロジック ---
      const forestAnalytics = useMemo(() => {
        const map = {};
        surveys.forEach(s => {
          if (!map[s.forestNo]) {
            map[s.forestNo] = {
              forestNo: s.forestNo,
              count: 0,
              totalDbh: 0,
              totalHeight: 0,
              luxValues: [],
              darkCount: 0,
              normalCount: 0,
              brightCount: 0
            };
          }
          const item = map[s.forestNo];
          item.count += 1;
          item.totalDbh += s.dbh;
          item.totalHeight += s.height;
          if (s.lux !== null && !isNaN(s.lux)) {
            item.luxValues.push(s.lux);
          }
          if (s.lightLevel === '暗い') item.darkCount += 1;
          else if (s.lightLevel === '普通') item.normalCount += 1;
          else if (s.lightLevel === '明るい') item.brightCount += 1;
        });

        return Object.values(map).map(item => {
          const avgDbh = +(item.totalDbh / item.count).toFixed(1);
          const avgHeight = +(item.totalHeight / item.count).toFixed(1);
          const avgLux = item.luxValues.length > 0
            ? Math.round(item.luxValues.reduce((a, b) => a + b, 0) / item.luxValues.length)
            : null;
          const lightScore = +((item.darkCount * 1 + item.normalCount * 2 + item.brightCount * 3) / item.count).toFixed(1);
          const needsThinning = (item.darkCount / item.count >= 0.5) || (avgLux !== null && avgLux < 1000);

          return {
            ...item,
            avgDbh,
            avgHeight,
            avgLux,
            lightScore,
            needsThinning
          };
        }).sort((a, b) => a.forestNo - b.forestNo);
      }, [surveys]);

      const thinningRecommendedForests = forestAnalytics.filter(f => f.needsThinning);
      const maxAvgDbh = Math.max(...forestAnalytics.map(f => f.avgDbh), 40);

      const filteredSurveys = sFilterForest === 'all'
        ? surveys
        : surveys.filter(s => s.forestNo === Number(sFilterForest));

      const filteredPatrols = pFilterStatus === 'all'
        ? patrols
        : patrols.filter(p => p.status === pFilterStatus);

      const unresolvedPatrolCount = patrols.filter(p => p.status !== '完了').length;

      return (
        <div className="min-h-screen flex flex-col pb-12">
          {/* トースト通知 */}
          {toastMsg && (
            <div className="fixed bottom-5 left-1/2 transform -translate-x-1/2 z-50 bg-emerald-800 text-white px-5 py-3 rounded-full shadow-xl font-bold text-xs sm:text-sm flex items-center gap-2 whitespace-nowrap">
              <span>🌿</span>
              <span>{toastMsg}</span>
            </div>
          )}

          {/* ヘッダー */}
          <header className="bg-gradient-to-r from-emerald-800 to-green-700 text-white shadow-md">
            <div className="max-w-4xl mx-auto px-4 py-4 sm:py-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
              <div>
                <div className="flex items-center gap-2">
                  <span className="text-2xl sm:text-3xl">🌳</span>
                  <h1 className="text-xl sm:text-2xl font-bold tracking-wide">
                    トトロの森 調査・パトロール帳
                  </h1>
                </div>
                <p className="text-emerald-100 text-xs sm:text-sm mt-1">
                  1号地〜67号地 森林モニタリング＆見回り共有（クラウド同期＆オフライン対応）
                </p>
              </div>

              {/* 同期ステータス＆手動同期ボタン */}
              <div className="flex flex-wrap items-center gap-2 self-start sm:self-center">
                {!isOnline ? (
                  <span className="bg-amber-600 text-white text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1 shadow-sm">
                    <span>📴</span>
                    <span>オフライン（端末保存中）</span>
                  </span>
                ) : hasPendingChanges ? (
                  <button
                    onClick={() => pushToCloud(surveys, patrols, false)}
                    className="bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold px-3 py-1.5 rounded-full flex items-center gap-1 shadow-sm animate-pulse"
                  >
                    <span>⬆️</span>
                    <span>未送信データを送信</span>
                  </button>
                ) : (
                  <span className="bg-emerald-900/60 text-emerald-100 text-xs px-3 py-1.5 rounded-full border border-emerald-500/40">
                    {syncStatus === 'syncing' ? '🔄 同期中...' : syncStatus === 'error' ? '⚠️ 通信エラー' : '☁️ クラウド同期済み'}
                  </span>
                )}

                <button
                  onClick={() => pullFromCloud(false)}
                  disabled={!isOnline || syncStatus === 'syncing'}
                  className="bg-white/15 hover:bg-white/25 disabled:opacity-40 text-white text-xs font-bold px-3 py-1.5 rounded-full border border-white/30 transition flex items-center gap-1"
                  title="スプレッドシートから最新データを取得"
                >
                  <span>🔄</span>
                  <span>最新読込</span>
                </button>
              </div>
            </div>

            {/* ナビゲーションタブ */}
            <nav className="max-w-4xl mx-auto px-2 sm:px-4 grid grid-cols-3 gap-1 sm:gap-2 pt-1">
              <button
                onClick={() => setActiveTab('survey')}
                className={`py-3 px-2 rounded-t-xl font-bold text-sm sm:text-base flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 transition ${
                  activeTab === 'survey'
                    ? 'bg-[#f4f8f5] text-emerald-900 shadow-inner'
                    : 'bg-emerald-900/40 text-emerald-100 hover:bg-emerald-900/60'
                }`}
              >
                <span className="text-lg">📏</span>
                <span>調査記録</span>
              </button>

              <button
                onClick={() => setActiveTab('patrol')}
                className={`py-3 px-2 rounded-t-xl font-bold text-sm sm:text-base flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 transition relative ${
                  activeTab === 'patrol'
                    ? 'bg-[#f4f8f5] text-emerald-900 shadow-inner'
                    : 'bg-emerald-900/40 text-emerald-100 hover:bg-emerald-900/60'
                }`}
              >
                <span className="text-lg">🚨</span>
                <span>パトロール報告</span>
                {unresolvedPatrolCount > 0 && (
                  <span className="bg-amber-500 text-white text-xs font-extrabold px-2 py-0.5 rounded-full">
                    {unresolvedPatrolCount}
                  </span>
                )}
              </button>

              <button
                onClick={() => setActiveTab('analysis')}
                className={`py-3 px-2 rounded-t-xl font-bold text-sm sm:text-base flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 transition ${
                  activeTab === 'analysis'
                    ? 'bg-[#f4f8f5] text-emerald-900 shadow-inner'
                    : 'bg-emerald-900/40 text-emerald-100 hover:bg-emerald-900/60'
                }`}
              >
                <span className="text-lg">📊</span>
                <span>データ比較・分析</span>
              </button>
            </nav>
          </header>

          {/* メインコンテンツ */}
          <main className="max-w-4xl w-full mx-auto px-4 pt-6 flex-1">
            {/* タブ1: 調査記録 */}
            {activeTab === 'survey' && (
              <div className="space-y-6">
                <section className="bg-white rounded-2xl shadow-sm border border-emerald-100 p-5 sm:p-6">
                  <h2 className="text-lg sm:text-xl font-bold text-emerald-900 border-b-2 border-emerald-100 pb-3 mb-5 flex items-center gap-2">
                    <span>🌱</span>
                    <span>新しい調査データを記録する</span>
                  </h2>

                  <form onSubmit={handleAddSurvey} className="space-y-5">
                    <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          森の番号（1〜67号地）
                        </label>
                        <select
                          value={sForestNo}
                          onChange={(e) => setSForestNo(Number(e.target.value))}
                          className="w-full h-12 px-3 rounded-xl border-2 border-emerald-200 bg-emerald-50/30 font-bold text-base focus:outline-none focus:border-emerald-600"
                        >
                          {FOREST_NUMBERS.map(num => (
                            <option key={num} value={num}>トトロの森 {num}号地</option>
                          ))}
                        </select>
                      </div>

                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          調査日
                        </label>
                        <input
                          type="date"
                          value={sDate}
                          onChange={(e) => setSDate(e.target.value)}
                          className="w-full h-12 px-3 rounded-xl border-2 border-emerald-200 text-base focus:outline-none focus:border-emerald-600"
                          required
                        />
                      </div>

                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          方形区番号
                        </label>
                        <select
                          value={sQuadrat}
                          onChange={(e) => setSQuadrat(e.target.value)}
                          className="w-full h-12 px-3 rounded-xl border-2 border-emerald-200 text-base focus:outline-none focus:border-emerald-600"
                        >
                          {['第1区', '第2区', '第3区', '第4区', '第5区'].map(q => (
                            <option key={q} value={q}>{q}</option>
                          ))}
                        </select>
                      </div>
                    </div>

                    <div>
                      <label className="block text-sm font-bold text-gray-700 mb-2">
                        主な樹種をタップして選択
                      </label>
                      <div className="grid grid-cols-2 sm:grid-cols-5 gap-2">
                        {['コナラ', 'クヌギ', 'アカマツ', 'ヒノキ', 'その他'].map(sp => (
                          <button
                            type="button"
                            key={sp}
                            onClick={() => setSSpecies(sp)}
                            className={`h-12 rounded-xl font-bold text-base border-2 transition ${
                              sSpecies === sp
                                ? 'bg-emerald-600 text-white border-emerald-600 shadow-sm'
                                : 'bg-white text-gray-700 border-gray-200 hover:bg-emerald-50'
                            }`}
                          >
                            {sp}
                          </button>
                        ))}
                      </div>
                    </div>

                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          幹の太さ（胸高直径 cm）<span className="text-red-500 ml-1">*</span>
                        </label>
                        <div className="relative">
                          <input
                            type="number"
                            step="0.1"
                            min="0"
                            placeholder="例: 24.5"
                            value={sDbh}
                            onChange={(e) => setSDbh(e.target.value)}
                            className="w-full h-12 pl-4 pr-12 rounded-xl border-2 border-emerald-200 text-lg font-bold focus:outline-none focus:border-emerald-600"
                            required
                          />
                          <span className="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500 font-bold">
                            cm
                          </span>
                        </div>
                      </div>

                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          樹高（木の高さ m）<span className="text-red-500 ml-1">*</span>
                        </label>
                        <div className="relative">
                          <input
                            type="number"
                            step="0.1"
                            min="0"
                            placeholder="例: 13.0"
                            value={sHeight}
                            onChange={(e) => setSHeight(e.target.value)}
                            className="w-full h-12 pl-4 pr-12 rounded-xl border-2 border-emerald-200 text-lg font-bold focus:outline-none focus:border-emerald-600"
                            required
                          />
                          <span className="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500 font-bold">
                            m
                          </span>
                        </div>
                      </div>
                    </div>

                    <div className="bg-emerald-50/50 p-4 rounded-xl border border-emerald-100">
                      <label className="block text-sm font-bold text-gray-700 mb-2">
                        林内の明るさ（感覚ボタン ＋ 照度計があれば数値も入力）
                      </label>
                      <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 items-center">
                        <div className="grid grid-cols-3 gap-2">
                          {[
                            { label: '明るい', icon: '☀️', activeClass: 'bg-amber-500 text-white border-amber-500' },
                            { label: '普通', icon: '⛅', activeClass: 'bg-emerald-600 text-white border-emerald-600' },
                            { label: '暗い', icon: '☁️', activeClass: 'bg-slate-700 text-white border-slate-700' }
                          ].map(item => (
                            <button
                              type="button"
                              key={item.label}
                              onClick={() => setSLightLevel(item.label)}
                              className={`h-12 rounded-xl font-bold text-sm sm:text-base border-2 flex items-center justify-center gap-1 transition ${
                                sLightLevel === item.label
                                  ? item.activeClass
                                  : 'bg-white text-gray-700 border-gray-200 hover:bg-gray-50'
                              }`}
                            >
                              <span>{item.icon}</span>
                              <span>{item.label}</span>
                            </button>
                          ))}
                        </div>

                        <div className="relative">
                          <input
                            type="number"
                            min="0"
                            placeholder="照度（任意）例: 1500"
                            value={sLux}
                            onChange={(e) => setSLux(e.target.value)}
                            className="w-full h-12 pl-4 pr-12 rounded-xl border-2 border-emerald-200 bg-white text-base focus:outline-none focus:border-emerald-600"
                          />
                          <span className="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500 font-bold">
                            lx
                          </span>
                        </div>
                      </div>
                    </div>

                    <div>
                      <label className="block text-sm font-bold text-gray-700 mb-1.5">
                        下層植生・メモ（見つけた植物や気づいたこと）
                      </label>
                      <textarea
                        rows="2"
                        placeholder="例：ササが多い、キンランの芽を発見、など"
                        value={sMemo}
                        onChange={(e) => setSMemo(e.target.value)}
                        className="w-full p-3 rounded-xl border-2 border-emerald-200 text-base focus:outline-none focus:border-emerald-600"
                      ></textarea>
                    </div>

                    <button
                      type="submit"
                      className="w-full h-14 bg-emerald-700 hover:bg-emerald-800 active:scale-[0.99] text-white font-bold text-lg rounded-xl shadow-md transition flex items-center justify-center gap-2"
                    >
                      <span>💾</span>
                      <span>この内容で記録を保存する</span>
                    </button>
                  </form>
                </section>

                <section className="space-y-3">
                  <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white p-4 rounded-2xl border border-emerald-100 shadow-sm">
                    <div className="flex items-center gap-2">
                      <h3 className="text-lg font-bold text-emerald-900">
                        📋 保存済みの調査記録（{filteredSurveys.length}件）
                      </h3>
                    </div>

                    <div className="flex flex-wrap items-center gap-2">
                      <select
                        value={sFilterForest}
                        onChange={(e) => setSFilterForest(e.target.value)}
                        className="h-10 px-3 rounded-lg border border-gray-300 text-sm font-bold bg-gray-50"
                      >
                        <option value="all">すべての森を表示</option>
                        {FOREST_NUMBERS.map(num => (
                          <option key={num} value={num}>{num}号地のみ</option>
                        ))}
                      </select>

                      <button
                        type="button"
                        onClick={handleExportSurveysCSV}
                        className="h-10 px-4 bg-teal-700 hover:bg-teal-800 text-white text-sm font-bold rounded-lg shadow-sm flex items-center gap-1.5 transition"
                      >
                        <span>📥</span>
                        <span>Excel用CSV出力</span>
                      </button>
                    </div>
                  </div>

                  {filteredSurveys.length === 0 ? (
                    <div className="bg-white rounded-2xl p-8 text-center text-gray-500 border border-dashed border-gray-300">
                      該当する調査記録がまだありません。上のフォームから登録してください。
                    </div>
                  ) : (
                    <div className="grid grid-cols-1 gap-3">
                      {filteredSurveys.map(item => (
                        <div
                          key={item.id}
                          className="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-emerald-100 hover:border-emerald-300 transition"
                        >
                          <div className="flex flex-wrap items-center justify-between gap-2 border-b border-gray-100 pb-2.5 mb-3">
                            <div className="flex items-center gap-2">
                              <span className="bg-emerald-700 text-white font-bold px-3 py-1 rounded-lg text-sm">
                                {item.forestNo}号地
                              </span>
                              <span className="bg-emerald-100 text-emerald-900 font-bold px-2.5 py-1 rounded-lg text-xs">
                                {item.quadrat}
                              </span>
                              <span className="text-gray-500 text-sm font-medium">
                                {item.date}
                              </span>
                            </div>

                            <button
                              onClick={() => handleDeleteSurvey(item.id)}
                              className="text-xs text-gray-400 hover:text-red-600 px-2 py-1 rounded"
                              title="削除"
                            >
                              🗑️ 削除
                            </button>
                          </div>

                          <div className="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-3">
                            <div className="bg-gray-50 p-2.5 rounded-xl">
                              <div className="text-xs text-gray-500">主な樹種</div>
                              <div className="font-bold text-base text-gray-800">{item.species}</div>
                            </div>
                            <div className="bg-gray-50 p-2.5 rounded-xl">
                              <div className="text-xs text-gray-500">幹の太さ</div>
                              <div className="font-bold text-base text-emerald-800">{item.dbh} cm</div>
                            </div>
                            <div className="bg-gray-50 p-2.5 rounded-xl">
                              <div className="text-xs text-gray-500">樹高</div>
                              <div className="font-bold text-base text-emerald-800">{item.height} m</div>
                            </div>
                            <div className="bg-gray-50 p-2.5 rounded-xl">
                              <div className="text-xs text-gray-500">林内の明るさ</div>
                              <div className="font-bold text-base flex items-center gap-1">
                                <span>
                                  {item.lightLevel === '明るい' ? '☀️' : item.lightLevel === '暗い' ? '☁️' : '⛅'}
                                </span>
                                <span>{item.lightLevel}</span>
                                {item.lux !== null && (
                                  <span className="text-xs text-gray-500 font-normal">({item.lux}lx)</span>
                                )}
                              </div>
                            </div>
                          </div>

                          {item.memo && (
                            <p className="text-sm text-gray-700 bg-emerald-50/40 p-3 rounded-xl">
                              📝 {item.memo}
                            </p>
                          )}
                        </div>
                      ))}
                    </div>
                  )}
                </section>
              </div>
            )}

            {/* タブ2: パトロール報告 */}
            {activeTab === 'patrol' && (
              <div className="space-y-6">
                <section className="bg-white rounded-2xl shadow-sm border border-emerald-100 p-5 sm:p-6">
                  <h2 className="text-lg sm:text-xl font-bold text-emerald-900 border-b-2 border-emerald-100 pb-3 mb-5 flex items-center gap-2">
                    <span>🚨</span>
                    <span>見回り・異常を報告する</span>
                  </h2>

                  <form onSubmit={handleAddPatrol} className="space-y-5">
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          森の番号（1〜67号地）
                        </label>
                        <select
                          value={pForestNo}
                          onChange={(e) => setPForestNo(Number(e.target.value))}
                          className="w-full h-12 px-3 rounded-xl border-2 border-emerald-200 bg-emerald-50/30 font-bold text-base focus:outline-none focus:border-emerald-600"
                        >
                          {FOREST_NUMBERS.map(num => (
                            <option key={num} value={num}>トトロの森 {num}号地</option>
                          ))}
                        </select>
                      </div>

                      <div>
                        <label className="block text-sm font-bold text-gray-700 mb-1.5">
                          重要度（緊急性）
                        </label>
                        <div className="grid grid-cols-3 gap-2">
                          {[
                            { label: '高', active: 'bg-red-600 text-white border-red-600' },
                            { label: '中', active: 'bg-amber-500 text-white border-amber-500' },
                            { label: '低', active: 'bg-emerald-600 text-white border-emerald-600' }
                          ].map(sev => (
                            <button
                              type="button"
                              key={sev.label}
                              onClick={() => setPSeverity(sev.label)}
                              className={`h-12 rounded-xl font-bold text-base border-2 transition ${
                                pSeverity === sev.label
                                  ? sev.active
                                  : 'bg-white text-gray-700 border-gray-200 hover:bg-gray-50'
                              }`}
                            >
                              {sev.label}
                            </button>
                          ))}
                        </div>
                      </div>
                    </div>

                    <div>
                      <label className="block text-sm font-bold text-gray-700 mb-2">
                        異常の種類を選択
                      </label>
                      <div className="grid grid-cols-2 sm:grid-cols-5 gap-2">
                        {['倒木', '木の病気・ナラ枯れ', '不法投棄', '外来植物', 'その他'].map(type => (
                          <button
                            type="button"
                            key={type}
                            onClick={() => setPIssueType(type)}
                            className={`min-h-[3rem] px-2 py-1.5 rounded-xl font-bold text-xs sm:text-sm border-2 transition ${
                              pIssueType === type
                                ? 'bg-emerald-700 text-white border-emerald-700 shadow-sm'
                                : 'bg-white text-gray-700 border-gray-200 hover:bg-emerald-50'
                            }`}
                          >
                            {type}
                          </button>
                        ))}
                      </div>
                    </div>

                    <div>
                      <label className="block text-sm font-bold text-gray-700 mb-1.5">
                        場所の目安
                      </label>
                      <input
                        type="text"
                        placeholder="例：北側入り口付近、案内看板の裏側など"
                        value={pLocation}
                        onChange={(e) => setPLocation(e.target.value)}
                        className="w-full h-12 px-4 rounded-xl border-2 border-emerald-200 text-base focus:outline-none focus:border-emerald-600"
                      />
                    </div>

                    <div>
                      <label className="block text-sm font-bold text-gray-700 mb-1.5">
                        状況メモ
                      </label>
                      <textarea
                        rows="2"
                        placeholder="例：太い枝が折れて道をふさいでいる。ロープで通行止めにした。"
                        value={pMemo}
                        onChange={(e) => setPMemo(e.target.value)}
                        className="w-full p-3 rounded-xl border-2 border-emerald-200 text-base focus:outline-none focus:border-emerald-600"
                      ></textarea>
                    </div>

                    <button
                      type="submit"
                      className="w-full h-14 bg-amber-600 hover:bg-amber-700 active:scale-[0.99] text-white font-bold text-lg rounded-xl shadow-md transition flex items-center justify-center gap-2"
                    >
                      <span>📢</span>
                      <span>パトロール報告を登録する</span>
                    </button>
                  </form>
                </section>

                <section className="space-y-3">
                  <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white p-4 rounded-2xl border border-emerald-100 shadow-sm">
                    <h3 className="text-lg font-bold text-emerald-900">
                      📋 パトロール報告一覧（{filteredPatrols.length}件）
                    </h3>

                    <div className="flex flex-wrap items-center gap-2">
                      <select
                        value={pFilterStatus}
                        onChange={(e) => setPFilterStatus(e.target.value)}
                        className="h-10 px-3 rounded-lg border border-gray-300 text-sm font-bold bg-gray-50"
                      >
                        <option value="all">すべて表示</option>
                        <option value="未対応">未対応のみ</option>
                        <option value="対応中">対応中のみ</option>
                        <option value="完了">完了のみ</option>
                      </select>

                      <button
                        type="button"
                        onClick={handleExportPatrolsCSV}
                        className="h-10 px-4 bg-teal-700 hover:bg-teal-800 text-white text-sm font-bold rounded-lg shadow-sm flex items-center gap-1.5 transition"
                      >
                        <span>📥</span>
                        <span>Excel用CSV出力</span>
                      </button>
                    </div>
                  </div>

                  {filteredPatrols.length === 0 ? (
                    <div className="bg-white rounded-2xl p-8 text-center text-gray-500 border border-dashed border-gray-300">
                      該当するパトロール報告はありません。
                    </div>
                  ) : (
                    <div className="grid grid-cols-1 gap-3">
                      {filteredPatrols.map(item => {
                        const severityBadge =
                          item.severity === '高'
                            ? 'bg-red-100 text-red-800 border-red-300'
                            : item.severity === '中'
                            ? 'bg-amber-100 text-amber-800 border-amber-300'
                            : 'bg-blue-100 text-blue-800 border-blue-300';

                        return (
                          <div
                            key={item.id}
                            className={`bg-white rounded-2xl p-4 sm:p-5 shadow-sm border-l-8 transition ${
                              item.status === '完了'
                                ? 'border-l-gray-300 opacity-80'
                                : item.severity === '高'
                                ? 'border-l-red-500'
                                : item.severity === '中'
                                ? 'border-l-amber-500'
                                : 'border-l-emerald-500'
                            }`}
                          >
                            <div className="flex flex-wrap items-center justify-between gap-2 mb-3">
                              <div className="flex flex-wrap items-center gap-2">
                                <span className="bg-emerald-800 text-white font-bold px-3 py-1 rounded-lg text-sm">
                                  {item.forestNo}号地
                                </span>
                                <span className="font-bold text-gray-800 text-base">
                                  {item.issueType}
                                </span>
                                <span className={`text-xs font-bold px-2.5 py-1 rounded-full border ${severityBadge}`}>
                                  重要度：{item.severity}
                                </span>
                                <span className="text-xs text-gray-500">{item.date}</span>
                              </div>

                              <button
                                onClick={() => handleDeletePatrol(item.id)}
                                className="text-xs text-gray-400 hover:text-red-600 px-2 py-1 rounded"
                              >
                                🗑️ 削除
                              </button>
                            </div>

                            <div className="text-sm text-gray-700 space-y-1.5 mb-4">
                              <div>
                                <span className="font-bold text-gray-600">📍 場所：</span>
                                <span>{item.location}</span>
                              </div>
                              {item.memo && (
                                <div className="bg-gray-50 p-3 rounded-xl">
                                  <span className="font-bold text-gray-600">📝 状況：</span>
                                  <span>{item.memo}</span>
                                </div>
                              )}
                            </div>

                            <div className="flex flex-wrap items-center justify-between gap-2 pt-3 border-t border-gray-100">
                              <span className="text-xs font-bold text-gray-500">対応ステータス：</span>
                              <div className="flex gap-1.5">
                                {[
                                  { label: '未対応', active: 'bg-red-600 text-white border-red-600' },
                                  { label: '対応中', active: 'bg-amber-500 text-white border-amber-500' },
                                  { label: '完了', active: 'bg-emerald-600 text-white border-emerald-600' }
                                ].map(st => (
                                  <button
                                    key={st.label}
                                    type="button"
                                    onClick={() => handleChangePatrolStatus(item.id, st.label)}
                                    className={`px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border-2 transition ${
                                      item.status === st.label
                                        ? st.active
                                        : 'bg-white text-gray-600 border-gray-200 hover:bg-gray-50'
                                    }`}
                                  >
                                    {st.label}
                                  </button>
                                ))}
                              </div>
                            </div>
                          </div>
                        );
                      })}
                    </div>
                  )}
                </section>
              </div>
            )}

            {/* タブ3: データ比較・分析 */}
            {activeTab === 'analysis' && (
              <div className="space-y-6">
                <section className="bg-gradient-to-br from-amber-50 to-orange-50 rounded-2xl shadow-sm border-2 border-amber-200 p-5 sm:p-6">
                  <div className="flex items-center gap-2 mb-3">
                    <span className="text-2xl">🪓</span>
                    <h2 className="text-lg sm:text-xl font-bold text-amber-900">
                      間伐・萌芽更新おすすめ判定
                    </h2>
                  </div>
                  <p className="text-sm text-amber-800 mb-4">
                    調査記録から「林内が暗い（暗い判定が50%以上、または平均照度1,000lx未満）」と分析された森を自動ピックアップしています。木が混み合って地面に光が届いていない可能性があります。
                  </p>

                  {thinningRecommendedForests.length === 0 ? (
                    <div className="bg-white/80 rounded-xl p-4 text-emerald-800 font-bold text-sm">
                      ✨ 現在、極端に暗い（間伐が急務な）森は見つかっていません。良好な状態です！
                    </div>
                  ) : (
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                      {thinningRecommendedForests.map(f => (
                        <div
                          key={f.forestNo}
                          className="bg-white rounded-xl p-4 border border-amber-300 shadow-sm flex items-start justify-between"
                        >
                          <div>
                            <div className="flex items-center gap-2 mb-1">
                              <span className="bg-amber-600 text-white font-bold px-2.5 py-0.5 rounded-lg text-sm">
                                トトロの森 {f.forestNo}号地
                              </span>
                              <span className="text-xs font-bold text-amber-700 bg-amber-100 px-2 py-0.5 rounded">
                                要チェック
                              </span>
                            </div>
                            <p className="text-xs text-gray-600 mt-1">
                              暗い記録：{f.darkCount}/{f.count}件
                              {f.avgLux !== null && ` ・ 平均照度：${f.avgLux} lx`}
                            </p>
                            <p className="text-xs text-gray-600">
                              平均の太さ：{f.avgDbh} cm（調査数 {f.count}件）
                            </p>
                          </div>
                          <span className="text-2xl">🌲</span>
                        </div>
                      ))}
                    </div>
                  )}
                </section>

                <section className="bg-white rounded-2xl shadow-sm border border-emerald-100 p-5 sm:p-6">
                  <h3 className="text-lg font-bold text-emerald-900 mb-1 flex items-center gap-2">
                    <span>📏</span>
                    <span>森ごとの「平均の幹の太さ（cm）」比較</span>
                  </h3>
                  <p className="text-xs text-gray-500 mb-5">
                    数字が大きいほど、太く育った大木が多い森です。
                  </p>

                  {forestAnalytics.length === 0 ? (
                    <p className="text-gray-500 text-sm">データがありません。</p>
                  ) : (
                    <div className="space-y-4">
                      {forestAnalytics.map(f => {
                        const widthPercent = Math.min(100, Math.round((f.avgDbh / maxAvgDbh) * 100));
                        return (
                          <div key={f.forestNo} className="space-y-1">
                            <div className="flex justify-between text-sm font-bold">
                              <span className="text-gray-800">
                                トトロの森 {f.forestNo}号地
                                <span className="text-xs font-normal text-gray-500 ml-2">
                                  (データ {f.count}件 / 平均樹高 {f.avgHeight}m)
                                </span>
                              </span>
                              <span className="text-emerald-800">{f.avgDbh} cm</span>
                            </div>
                            <div className="w-full h-6 bg-gray-100 rounded-full overflow-hidden p-0.5">
                              <div
                                className="h-full bg-gradient-to-r from-emerald-500 to-green-700 rounded-full transition-all duration-500"
                                style={{ width: `${widthPercent}%` }}
                              ></div>
                            </div>
                          </div>
                        );
                      })}
                    </div>
                  )}
                </section>

                <section className="bg-white rounded-2xl shadow-sm border border-emerald-100 p-5 sm:p-6">
                  <h3 className="text-lg font-bold text-emerald-900 mb-1 flex items-center gap-2">
                    <span>☀️</span>
                    <span>森ごとの「林内の明るさ」比較</span>
                  </h3>
                  <p className="text-xs text-gray-500 mb-5">
                    明るい（3.0）〜暗い（1.0）のスコアと照度（lx）の一覧です。
                  </p>

                  <div className="space-y-3">
                    {forestAnalytics.map(f => {
                      const lightPercent = Math.round((f.lightScore / 3) * 100);
                      const barColor =
                        f.lightScore >= 2.5
                          ? 'from-amber-400 to-yellow-500'
                          : f.lightScore >= 1.8
                          ? 'from-emerald-400 to-teal-500'
                          : 'from-slate-500 to-slate-700';

                      return (
                        <div key={f.forestNo} className="space-y-1">
                          <div className="flex justify-between text-sm font-bold">
                            <span className="text-gray-800">
                              トトロの森 {f.forestNo}号地
                              {f.avgLux !== null && (
                                <span className="text-xs font-normal text-gray-500 ml-2">
                                  (平均照度: {f.avgLux} lx)
                                </span>
                              )}
                            </span>
                            <span className="text-gray-700">
                              {f.lightScore >= 2.5 ? '☀️ 明るい' : f.lightScore >= 1.8 ? '⛅ 普通' : '☁️ 暗い'}
                              <span className="text-xs text-gray-400 ml-1">({f.lightScore}/3.0)</span>
                            </span>
                          </div>
                          <div className="w-full h-5 bg-gray-100 rounded-full overflow-hidden p-0.5">
                            <div
                              className={`h-full bg-gradient-to-r ${barColor} rounded-full transition-all duration-500`}
                              style={{ width: `${lightPercent}%` }}
                            ></div>
                          </div>
                        </div>
                      );
                    })}
                  </div>
                </section>

                <section className="bg-white rounded-2xl shadow-sm border border-gray-200 p-5 flex flex-col sm:flex-row items-center justify-between gap-4">
                  <div>
                    <h4 className="font-bold text-gray-800 text-sm">データのバックアップと初期化</h4>
                    <p className="text-xs text-gray-500">
                      Googleスプレッドシートと自動同期されていますが、CSV出力も可能です。
                    </p>
                  </div>
                  <div className="flex flex-wrap gap-2">
                    <button
                      onClick={handleExportSurveysCSV}
                      className="px-3 py-2 bg-teal-700 text-white text-xs font-bold rounded-lg hover:bg-teal-800"
                    >
                      📥 調査記録CSV
                    </button>
                    <button
                      onClick={handleExportPatrolsCSV}
                      className="px-3 py-2 bg-teal-700 text-white text-xs font-bold rounded-lg hover:bg-teal-800"
                    >
                      📥 パトロールCSV
                    </button>
                    <button
                      onClick={handleResetSampleData}
                      className="px-3 py-2 bg-gray-200 text-gray-700 text-xs font-bold rounded-lg hover:bg-gray-300"
                    >
                      🔄 初期データに戻す
                    </button>
                  </div>
                </section>
              </div>
            )}
          </main>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
