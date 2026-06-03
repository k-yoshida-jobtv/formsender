# formsender[form-sender.user.js](https://github.com/user-attachments/files/28544390/form-sender.user.js)
// ==UserScript==
// @name         Form Sender (営業フォーム自動入力・送信)
// @namespace    https://github.com/makoto/web-scraper
// @version      1.0.0
// @description  問い合わせフォームを自動判定して定型文を入力。対象URLリストを1件ずつ巡回し、テストモード（送信直前で停止＝最終クリックは人間）/本番モード（自動送信）を切替。Web Scraper の姉妹ツール。
// @author       makoto
// @match        *://*/*
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_deleteValue
// @run-at       document-idle
// @noframes
// ==/UserScript==

/*
 ───────────────────────────────────────────────────────────────────
 使い方（基本フロー）
 ───────────────────────────────────────────────────────────────────
 1. 「定型文」に会社名・氏名・メール・本文など共通で送る値を入力（全サイト共通）
 2. 「対象URL」に問い合わせフォームのURLを取込（貼り付け / CSV / 1行1URL）
    ・Web Scraper で集めた detail-urls CSV をそのまま使い回せます
 3. 1サイトでフォームを開き「このページをテスト入力」で自動判定の精度を確認
    ・拾えない項目があれば「項目を手動指定」でクリックしてロールを割当（サイトごとに保存）
 4. モードを選び「▶ 開始」
    ・テスト: 各フォームを自動入力 → 送信ボタンを強調して【停止】。人が目視確認して送信
    ・本番:   自動入力 → 確認画面 → 送信 まで全自動（best-effort・要事前検証）
 5. 結果は「ログ」と footer に表示。送信結果CSVをダウンロード可能

 ・対象URLを実ページとして開いて操作するため、CSRF/JS/確認画面のあるフォームにも対応
 ・遷移をまたいで自動再開（状態はブラウザGMストレージに保存）
 ・定型文/対象URL/モードはブラウザ内に保存。項目の手動指定はサイト(ホスト名)ごとに保存
 ───────────────────────────────────────────────────────────────────
 注意: 本ツールは正当な業務（B2B問い合わせフォーム営業等）での利用を想定しています。
       送信先の利用規約・特定電子メール法等を遵守し、無差別/大量の迷惑送信には使わないでください。
       本番モードの自動送信は誤送信リスクがあるため、必ずテストモードで事前検証してください。
 ───────────────────────────────────────────────────────────────────
*/

(function () {
  'use strict';
  if (window.top !== window.self) return;
  if (!document.body) return;

  const PANEL_ID = 'fs-sender-panel';
  const HILITE_ID = 'fs-sender-hilite';

  // ── ストレージキー（値・対象・設定・ログ・実行状態はグローバル / 項目対応はホスト別）──
  const K_VALUES = 'fs_values_v1';
  const K_TARGETS = 'fs_targets_v1';
  const K_SETTINGS = 'fs_settings_v1';
  const K_LOG = 'fs_log_v1';
  const K_RUN = 'fs_run_v1';
  const K_MAP = 'fs_map_v1::' + location.hostname;

  // ── ロール定義（フォーム項目の種類とキーワード辞書）──
  // kw: 項目の name/id/placeholder/label 等にこの語が含まれると一致（長い語ほど強い）
  const ROLES = [
    { key: 'company',    label: '会社名',        kw: ['会社名', '貴社名', '御社名', '法人名', '企業名', '団体名', '社名', '会社', '法人', '企業', 'company', 'corporate', 'organization', '屋号'] },
    { key: 'companyKana',label: '会社名(カナ)',  kw: ['会社名カナ', '会社名フリガナ', '法人名カナ', '会社カナ', 'companykana'] },
    { key: 'dept',       label: '部署',          kw: ['部署', '部門', '所属', 'department', 'division'] },
    { key: 'sei',        label: '姓',            kw: ['姓', '苗字', '名字', 'lastname', 'last-name', 'last_name', 'family', 'sei', 'lname'] },
    { key: 'mei',        label: '名',            kw: ['名（', '名(', 'firstname', 'first-name', 'first_name', 'fname', 'mei'] },
    { key: 'seiKana',    label: 'セイ',          kw: ['セイ', '姓カナ', '姓ふりがな', 'せい'] },
    { key: 'meiKana',    label: 'メイ',          kw: ['メイ', '名カナ', '名ふりがな', 'めい'] },
    { key: 'kana',       label: 'フリガナ',      kw: ['フリガナ', 'ふりがな', 'カナ', 'kana', 'furigana', 'よみがな', '読み仮名', 'ruby'] },
    { key: 'name',       label: '氏名',          kw: ['お名前', 'ご担当者', 'ご芳名', '担当者名', '担当者', '氏名', 'フルネーム', 'your name', 'fullname', 'full-name', 'name', '担当', '名前'] },
    { key: 'emailConfirm',label:'メール(確認)',  kw: ['メール確認', 'メールアドレス（確認', 'メール（確認', 'email_confirm', 'mail_confirm', 'email2', 'mail2', 'confirm', '再入力', 'retype'] },
    { key: 'email',      label: 'メール',        kw: ['メールアドレス', 'eメール', 'メール', 'e-mail', 'email', 'mail', 'アドレス'] },
    { key: 'tel',        label: '電話',          kw: ['電話番号', '電話', 'tel', 'phone', '携帯', '連絡先番号'] },
    { key: 'fax',        label: 'FAX',           kw: ['fax', 'ファックス', 'ファクシミリ'] },
    { key: 'zip',        label: '郵便番号',      kw: ['郵便番号', '郵便', 'zip', 'postal', 'postcode', 'zipcode'] },
    { key: 'pref',       label: '都道府県',      kw: ['都道府県', 'prefecture', 'pref'] },
    { key: 'address',    label: '住所',          kw: ['ご住所', '住所', '所在地', 'address', '番地', '市区町村', '建物'] },
    { key: 'url',        label: 'URL',           kw: ['ホームページ', 'ｈｐ', 'website', 'web site', 'homepage', 'ＵＲＬ', 'url', 'サイトurl', '貴社url'] },
    { key: 'subject',    label: '件名',          kw: ['件名', '題名', 'タイトル', 'subject', '用件'] },
    { key: 'category',   label: '種別/区分',     kw: ['お問い合わせの種類', 'お問い合わせ種別', 'ご用件', 'お問合せ種別', '種別', '区分', 'カテゴリ', 'category', '種類'] },
    { key: 'body',       label: '本文/内容',     kw: ['お問い合わせ内容', '問い合わせ内容', 'お問合せ内容', 'ご相談内容', 'ご質問内容', 'お問い合わせ', 'ご相談', 'ご質問', 'メッセージ', 'message', 'comment', 'コメント', '内容', '本文', '詳細', '備考', 'inquiry', '質問', '相談'] },
    { key: 'agree',      label: '個人情報同意',  kw: ['同意', '承諾', '個人情報', 'プライバシー', 'agree', 'privacy', '取扱', '取り扱い', '規約'] },
  ];
  const ROLE_BY_KEY = Object.fromEntries(ROLES.map((r) => [r.key, r]));

  // 値（定型文）として人が編集するキー
  const VALUE_FIELDS = [
    { key: 'company', label: '会社名' }, { key: 'companyKana', label: '会社名(カナ)' },
    { key: 'dept', label: '部署' }, { key: 'name', label: '氏名(フル)' },
    { key: 'sei', label: '姓' }, { key: 'mei', label: '名' },
    { key: 'kana', label: 'フリガナ(フル)' }, { key: 'seiKana', label: 'セイ' }, { key: 'meiKana', label: 'メイ' },
    { key: 'email', label: 'メール' }, { key: 'tel', label: '電話' }, { key: 'fax', label: 'FAX' },
    { key: 'zip', label: '郵便番号' }, { key: 'pref', label: '都道府県' }, { key: 'address', label: '住所' },
    { key: 'url', label: 'URL' }, { key: 'subject', label: '件名' }, { key: 'body', label: '本文', area: true },
    { key: 'category', label: 'select既定(部分一致語)' },
  ];

  function defaultValues() {
    return {
      company: '', companyKana: '', dept: '', name: '', sei: '', mei: '',
      kana: '', seiKana: '', meiKana: '', email: '', tel: '', fax: '',
      zip: '', pref: '', address: '', url: '', subject: 'サービスのご案内',
      body: 'お世話になっております。\n貴社のお問い合わせフォームよりご連絡いたしました。\n\n（ここに本文を記入してください）\n\nご検討のほどよろしくお願いいたします。',
      category: '',
    };
  }
  function defaultSettings() {
    return { mode: 'test', delayMs: 4000, maxErrors: 5, autoConfirm: true, submitNav: true };
  }

  // ── 永続化 ────────────────────────────────────────────────────────
  const jget = (k, d) => { try { const r = GM_getValue(k, null); return r ? JSON.parse(r) : d; } catch (e) { return d; } };
  const jset = (k, v) => { try { GM_setValue(k, JSON.stringify(v)); } catch (e) {} };
  const jdel = (k) => { try { GM_deleteValue(k); } catch (e) {} };

  let values = Object.assign(defaultValues(), jget(K_VALUES, {}));
  let settings = Object.assign(defaultSettings(), jget(K_SETTINGS, {}));
  let targets = jget(K_TARGETS, []);
  let hostMap = jget(K_MAP, {});  // { roleKey: cssSelector }
  let sendLog = jget(K_LOG, []);  // [{url, status, msg, ts}]

  const saveValues = () => jset(K_VALUES, values);
  const saveSettings = () => jset(K_SETTINGS, settings);
  const saveTargets = () => jset(K_TARGETS, targets);
  const saveHostMap = () => jset(K_MAP, hostMap);
  const saveLog = () => jset(K_LOG, sendLog.slice(-2000));

  // ── 基本ユーティリティ ────────────────────────────────────────────
  const $ = (sel, root) => (root || document).querySelector(sel);
  const $$ = (sel, root) => Array.from((root || document).querySelectorAll(sel));
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const esc = (s) => String(s == null ? '' : s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
  const norm = (s) => String(s || '').toLowerCase().replace(/[\s　]+/g, '');
  function hostOf(u) { try { return new URL(u).hostname; } catch (e) { return ''; } }

  // ── 要素ピッカー（ホバー→クリック）────────────────────────────────
  let pickerActive = false;
  function startPicker(onPick) {
    if (pickerActive) return;
    pickerActive = true;
    document.body.classList.add('fs-picking');
    const hi = document.createElement('div'); hi.id = HILITE_ID; document.body.appendChild(hi);
    const tip = document.createElement('div'); tip.id = 'fs-picker-tip';
    tip.textContent = 'フォーム項目をクリック / Escで中止'; document.body.appendChild(tip);
    let target = null;
    const inPanel = (el) => el && el.closest && el.closest('#' + PANEL_ID);
    function onMove(e) {
      const el = document.elementFromPoint(e.clientX, e.clientY);
      if (!el || inPanel(el) || el.id === HILITE_ID || el.id === 'fs-picker-tip') return;
      target = el;
      const r = el.getBoundingClientRect();
      hi.style.cssText = `position:fixed;left:${r.left}px;top:${r.top}px;width:${r.width}px;height:${r.height}px;border:2px solid #2563eb;background:rgba(37,99,235,.14);z-index:2147483646;pointer-events:none;border-radius:3px;`;
      tip.style.left = Math.min(e.clientX + 14, window.innerWidth - 240) + 'px';
      tip.style.top = (e.clientY + 16) + 'px';
    }
    function onClick(e) {
      if (inPanel(e.target)) return;
      e.preventDefault(); e.stopPropagation();
      const picked = target || e.target; cleanup(); onPick(picked);
    }
    function onKey(e) { if (e.key === 'Escape') cleanup(); }
    function cleanup() {
      pickerActive = false; document.body.classList.remove('fs-picking');
      document.removeEventListener('mousemove', onMove, true);
      document.removeEventListener('click', onClick, true);
      document.removeEventListener('keydown', onKey, true);
      hi.remove(); tip.remove();
    }
    document.addEventListener('mousemove', onMove, true);
    document.addEventListener('click', onClick, true);
    document.addEventListener('keydown', onKey, true);
  }

  // 要素 → 安定したCSSセレクタ（Web Scraper の buildSelector と同方針）
  function buildSelector(el) {
    if (!el || el.nodeType !== 1) return '';
    const parts = []; let cur = el, depth = 0;
    while (cur && cur.nodeType === 1 && cur !== document.documentElement && depth < 6) {
      if (cur.id && /^[A-Za-z][\w-]*$/.test(cur.id) && document.querySelectorAll('#' + CSS.escape(cur.id)).length === 1) {
        parts.unshift('#' + cur.id); break;
      }
      let token = cur.nodeName.toLowerCase();
      const cls = Array.from(cur.classList).filter((c) => /^[A-Za-z][\w-]*$/.test(c) && !/[0-9]/.test(c) && !/(active|selected|hover|focus|current|open|error|invalid)/i.test(c));
      if (cls.length) token += '.' + cls.slice(0, 3).join('.');
      const p = cur.parentElement;
      if (p) {
        const same = Array.from(p.children).filter((c) => c.nodeName === cur.nodeName);
        if (same.length > 1) token += `:nth-of-type(${same.indexOf(cur) + 1})`;
      }
      parts.unshift(token); cur = cur.parentElement; depth++;
    }
    return parts.join(' > ');
  }

  // ── フォーム項目のコンテキスト文字列（自動判定用）──
  // 入力欄に紐づくラベル/見出し/プレースホルダ等を1つの文字列にまとめる
  function fieldContext(el) {
    const bits = [];
    bits.push(el.name || '', el.id || '', el.getAttribute('placeholder') || '', el.getAttribute('aria-label') || '', el.getAttribute('title') || '');
    // <label for> / 親<label>
    try {
      if (el.labels && el.labels.length) bits.push(...Array.from(el.labels).map((l) => l.textContent));
    } catch (e) {}
    const wrapLabel = el.closest('label'); if (wrapLabel) bits.push(wrapLabel.textContent);
    // テーブル/定義リスト型: 同じ行の見出しセル
    const td = el.closest('td, dd, li, div');
    if (td) {
      const row = td.closest('tr');
      if (row) { const th = row.querySelector('th, td'); if (th && th !== td) bits.push(th.textContent); }
      const dl = td.closest('dl');
      if (dl && td.tagName === 'DD') { const dt = td.previousElementSibling; if (dt && dt.tagName === 'DT') bits.push(dt.textContent); }
    }
    // 直前のテキストノード/見出し要素
    const prev = el.previousElementSibling; if (prev && prev.children.length === 0) bits.push(prev.textContent);
    return norm(bits.join(' / ')).slice(0, 300);
  }

  function scoreRole(ctx, role) {
    let s = 0;
    for (const kw of role.kw) { if (ctx.includes(norm(kw))) s = Math.max(s, kw.length); }
    return s;
  }

  // フォーム内の入力欄を走査してロールを割当 → [{el, role, by}]
  // by: 'map'(ホスト手動指定) | 'auto'(自動判定)
  function detectFields(form) {
    const root = form || document;
    const out = [];
    const used = new Set();

    // 1) ホスト手動指定を最優先で適用
    for (const [roleKey, sel] of Object.entries(hostMap)) {
      if (!sel) continue;
      let el = null; try { el = root.querySelector(sel) || document.querySelector(sel); } catch (e) {}
      if (el && !used.has(el)) { out.push({ el, role: roleKey, by: 'map' }); used.add(el); }
    }

    // 2) 残りを自動判定
    const fields = $$('input, textarea, select', root).filter((el) => {
      if (used.has(el)) return false;
      const t = (el.type || '').toLowerCase();
      if (['hidden', 'submit', 'button', 'image', 'reset', 'file', 'password'].includes(t)) return false;
      if (el.offsetParent === null && el.type !== 'checkbox' && el.type !== 'radio') return false; // 非表示は除外
      if (el.disabled) return false;
      return true;
    });

    // 姓/名・セイ/メイ が両方ありそうかを先に判定（split name 用）
    for (const el of fields) {
      if (used.has(el)) continue;
      const tag = el.nodeName.toLowerCase();
      const type = (el.type || '').toLowerCase();
      const ctx = fieldContext(el);

      // textarea は本文を最優先（キーワードが弱くても本文扱い）
      if (tag === 'textarea') {
        let best = bestRole(ctx, ['body', 'address']);
        out.push({ el, role: best || 'body', by: 'auto' }); used.add(el); continue;
      }
      if (tag === 'select') {
        let best = bestRole(ctx, ['pref', 'category', 'subject']);
        if (best) { out.push({ el, role: best, by: 'auto' }); used.add(el); }
        else { out.push({ el, role: 'category', by: 'auto' }); used.add(el); } // 不明selectは種別扱い
        continue;
      }
      if (type === 'checkbox') {
        const r = bestRole(ctx, ['agree']);
        if (r) { out.push({ el, role: 'agree', by: 'auto' }); used.add(el); }
        continue;
      }
      if (type === 'radio') continue; // ラジオは自動入力しない

      // text / email / tel / number / url 等
      let best = bestRole(ctx, null);
      if (best) { out.push({ el, role: best, by: 'auto' }); used.add(el); }
    }

    // email と emailConfirm の整合（confirm が email より先に取られた場合の調整は scoreRole 順で概ねOK）
    return out;
  }

  // ctx に対して最もスコアの高いロールを返す。allow を指定するとその範囲に限定
  function bestRole(ctx, allow) {
    let bestKey = null, bestScore = 0;
    for (const role of ROLES) {
      if (allow && !allow.includes(role.key)) continue;
      const s = scoreRole(ctx, role);
      if (s > bestScore) { bestScore = s; bestKey = role.key; }
    }
    return bestScore > 0 ? bestKey : null;
  }

  // フォームの特定（textarea を含む、または入力欄が最も多い form）
  function findMainForm() {
    const forms = $$('form').filter((f) => f.offsetParent !== null || f.querySelector('textarea'));
    if (!forms.length) return document.querySelector('form') || null;
    let best = null, bestScore = -1;
    for (const f of forms) {
      const inputs = f.querySelectorAll('input:not([type=hidden]), textarea, select').length;
      const hasArea = f.querySelector('textarea') ? 50 : 0;
      const score = inputs + hasArea;
      if (score > bestScore) { bestScore = score; best = f; }
    }
    return best;
  }

  // ── 値の入力（React/Vue対応のネイティブsetter＋イベント発火）──
  function setNativeValue(el, val) {
    const proto = el.nodeName === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
    const setter = Object.getOwnPropertyDescriptor(proto, 'value') ? Object.getOwnPropertyDescriptor(proto, 'value').set : null;
    try { el.focus(); } catch (e) {}
    if (setter) setter.call(el, val); else el.value = val;
    el.dispatchEvent(new Event('input', { bubbles: true }));
    el.dispatchEvent(new Event('change', { bubbles: true }));
    el.dispatchEvent(new KeyboardEvent('keyup', { bubbles: true }));
    try { el.blur(); } catch (e) {}
  }

  function valueForRole(roleKey, detected) {
    switch (roleKey) {
      case 'emailConfirm': return values.email;
      case 'name': {
        if (values.name) return values.name;
        return [values.sei, values.mei].filter(Boolean).join(' ');
      }
      case 'kana': {
        if (values.kana) return values.kana;
        return [values.seiKana, values.meiKana].filter(Boolean).join(' ');
      }
      default: return values[roleKey] != null ? values[roleKey] : '';
    }
  }

  // select に値を設定（部分一致でoption選択）
  function setSelect(el, roleKey) {
    const opts = Array.from(el.options || []);
    if (!opts.length) return false;
    let want = '';
    if (roleKey === 'pref') want = values.pref;
    else if (roleKey === 'category') want = values.category;
    else if (roleKey === 'subject') want = values.subject;
    if (!want) return false;
    const w = norm(want);
    let hit = opts.find((o) => norm(o.textContent) === w) || opts.find((o) => norm(o.textContent).includes(w) && o.value);
    if (!hit) return false;
    el.value = hit.value;
    el.dispatchEvent(new Event('change', { bubbles: true }));
    return true;
  }

  // フォームに値を入力。highlight=true で入力済み欄を緑枠
  function fillForm(detected) {
    let filled = 0, skipped = 0;
    const summary = {};
    for (const { el, role, by } of detected) {
      const r = ROLE_BY_KEY[role];
      const label = r ? r.label : role;
      if (role === 'agree') {
        if (el.type === 'checkbox' && !el.checked) { el.click(); }
        markFilled(el); filled++; summary[label] = '✓同意'; continue;
      }
      if (el.nodeName === 'SELECT') {
        if (setSelect(el, role)) { markFilled(el); filled++; summary[label] = '(選択)'; }
        else { summary[label] = '×select値なし'; skipped++; }
        continue;
      }
      const v = valueForRole(role);
      if (!v) { skipped++; summary[label] = '×値なし'; continue; }
      setNativeValue(el, v);
      markFilled(el); filled++;
      summary[label] = (by === 'map' ? '[手動]' : '') + (String(v).length > 16 ? String(v).slice(0, 16) + '…' : v);
    }
    return { filled, skipped, summary };
  }

  function markFilled(el) {
    try {
      el.dataset.fsFilled = '1';
      el.style.outline = '2px solid #16a34a';
      el.style.outlineOffset = '1px';
    } catch (e) {}
  }
  function clearMarks() {
    $$('[data-fs-filled]').forEach((el) => { el.style.outline = ''; delete el.dataset.fsFilled; });
    const b = $('#' + HILITE_ID + '-btn'); if (b) b.remove();
  }

  // ── 送信ボタンの検出 ──────────────────────────────────────────────
  const SEND_FINAL_KW = ['送信する', 'この内容で送信', '上記の内容で送信', '送信', 'send', '送信内容を送信'];
  const CONFIRM_KW = ['確認', '入力内容を確認', '確認画面', '次へ', 'confirm', 'next', '内容確認'];
  function findButtons(form) {
    const root = form || document;
    const cands = $$('button, input[type=submit], input[type=button], a[role=button]', root).filter((b) => b.offsetParent !== null && !b.disabled);
    return cands.map((b) => ({ el: b, text: norm(b.value || b.textContent || b.getAttribute('aria-label') || '') }));
  }
  function pickButton(form, keywords) {
    const btns = findButtons(form);
    for (const kw of keywords) {
      const k = norm(kw);
      const hit = btns.find((b) => b.text.includes(k));
      if (hit) return hit.el;
    }
    return null;
  }
  // 送信/確認ボタンを推定（確認画面なら send、入力画面なら confirm優先→なければsend）
  function findSubmitButton(form, kind) {
    if (kind === 'send') return pickButton(form, SEND_FINAL_KW) || pickButton(form, ['submit']) || genericSubmit(form);
    // 入力画面: 確認ボタンがあればそれ、無ければ送信
    return pickButton(form, CONFIRM_KW) || pickButton(form, SEND_FINAL_KW) || genericSubmit(form);
  }
  function genericSubmit(form) {
    return (form || document).querySelector('button[type=submit], input[type=submit], button:not([type])');
  }

  // ── ページ種別の判定 ──────────────────────────────────────────────
  const SUCCESS_KW = ['ありがとうございま', '送信が完了', '送信完了', '受け付けました', '受付けました', '送信しました', '完了しました', 'thank you', 'thankyou', 'お問い合わせを受', '送信を受け付'];
  const SUCCESS_URL = /(thanks|thank|complete|finish|done|sent|comp|success|received)/i;
  function pageKind(form) {
    const text = norm(document.body.innerText || document.body.textContent || '').slice(0, 4000);
    const url = location.href;
    const hasSuccess = SUCCESS_KW.some((k) => text.includes(norm(k)));
    if (hasSuccess || SUCCESS_URL.test(location.pathname + location.search)) {
      // ただし入力フォームがまだ大量にある場合は誤判定回避
      const editable = $$('textarea, input[type=text], input[type=email], input[type=tel]').filter((e) => e.offsetParent !== null && !e.readOnly && !e.value).length;
      if (editable < 2) return 'success';
    }
    const f = form || findMainForm();
    const editable = f ? $$('textarea, input[type=text], input[type=email], input[type=tel], input:not([type])', f).filter((e) => e.offsetParent !== null && !e.readOnly).length : 0;
    if (editable >= 1) return 'form';
    // 編集欄がほぼ無く、送信系ボタンがある → 確認画面
    if (pickButton(f, SEND_FINAL_KW)) return 'confirm';
    return 'unknown';
  }

  // ── 実行ステートマシン（遷移をまたいで自動再開）──
  // run = {active, paused, mode, idx, step, clicks, errors, navAt, lastUrl, repeats}
  // step: 'navigate'(対象へ移動中) | 'submitted'(クリック後・確認/完了待ち)
  let run = jget(K_RUN, null);
  function saveRun() { if (run) { run.ts = Date.now(); jset(K_RUN, run); } else jdel(K_RUN); }

  function beginRun() {
    if (!targets.length) { logLine('⚠ 対象URLがありません'); return; }
    if (!values.body && !values.company) { if (!confirm('定型文（本文・会社名等）が空のようです。続行しますか？')) return; }
    run = { active: true, paused: false, mode: settings.mode, idx: 0, step: 'navigate', clicks: 0, errors: 0, repeats: 0, lastUrl: '', results: [] };
    saveRun();
    clearLog();
    logLine(`◆ 送信開始 [${run.mode === 'test' ? 'テスト(送信直前で停止)' : '本番(自動送信)'}] 対象 ${targets.length} 件`);
    logLine(`   間隔 ${settings.delayMs}ms / エラー上限 ${settings.maxErrors}`);
    renderRunUI();
    gotoCurrent();
  }
  function gotoCurrent() {
    const t = targets[run.idx];
    if (!t) { finishRun('全件完了'); return; }
    run.step = 'navigate'; run.clicks = 0; saveRun();
    logLine(`― [${run.idx + 1}/${targets.length}] ${t}`);
    if (location.href === t) { setTimeout(processPage, 600); }
    else location.href = t;
  }
  function recordResult(status, msg) {
    const url = targets[run.idx] || location.href;
    const rec = { url, status, msg: msg || '', ts: Date.now() };
    run.results.push(rec); sendLog.push(rec); saveLog();
    logLine(`   ${status === 'ok' ? '✅' : status === 'manual' ? '🟡' : status === 'uncertain' ? '❔' : '❌'} ${status} ${msg ? '— ' + msg : ''}`);
  }
  function advance(status, msg) {
    if (status) recordResult(status, msg);
    if (status === 'error') run.errors++;
    if (settings.maxErrors && run.errors >= settings.maxErrors) { finishRun(`エラー上限(${settings.maxErrors})到達`); return; }
    run.idx++;
    if (run.idx >= targets.length) { finishRun('全件完了'); return; }
    saveRun(); renderRunUI();
    const wait = Math.max(0, settings.delayMs | 0);
    setStatus(`次の1件まで ${Math.round(wait / 1000)}秒待機…`);
    setTimeout(gotoCurrent, wait);
  }
  function finishRun(why) {
    const ok = run.results.filter((r) => r.status === 'ok').length;
    const man = run.results.filter((r) => r.status === 'manual').length;
    logLine(`■ 終了（${why}）: 成功 ${ok} / 手動待ち ${man} / 全 ${run.results.length}`);
    setStatus(`✔ 終了: 成功${ok} / ${run.results.length}件`);
    run.active = false; saveRun(); run = null; jdel(K_RUN);
    renderRunUI(); updateLogCount();
  }
  function stopRun() { if (run) { logLine('■ ユーザー停止'); run.active = false; } run = null; jdel(K_RUN); renderRunUI(); setStatus('停止しました'); }

  // 1ページの処理（遷移後の再開でも呼ばれる）
  async function processPage() {
    if (!run || !run.active || run.paused) return;
    // 同一URLの過剰リロード検知（ループ防止）
    if (run.lastUrl === location.href) { run.repeats = (run.repeats || 0) + 1; } else { run.repeats = 0; run.lastUrl = location.href; }
    if (run.repeats > 3) { advance('error', '同一ページの繰返し（ループ防止で打切り）'); return; }
    saveRun();

    const form = findMainForm();
    const kind = pageKind(form);

    if (kind === 'success') { advance('ok', '送信完了を検知'); return; }

    if (run.step === 'submitted') {
      // クリック後に来たページ
      if (kind === 'confirm') {
        if (run.mode === 'test') { stopForManual(form, '確認画面です。内容を確認し、送信ボタンを押してください'); return; }
        if (run.clicks >= 3) { advance('uncertain', '確認クリック上限'); return; }
        const send = findSubmitButton(form, 'send');
        if (send) { run.clicks++; saveRun(); logLine('   確認画面 → 送信ボタンをクリック'); clickAndWait(send); return; }
        advance('uncertain', '確認画面だが送信ボタン不明'); return;
      }
      if (kind === 'form') {
        // 確認画面で入力が再表示されている / バリデーションエラーの可能性
        const det = detectFields(form);
        const { filled } = fillForm(det);
        logLine(`   再表示フォームに ${filled} 項目補完`);
        if (run.mode === 'test') { stopForManual(form, '入力済み。内容確認のうえ送信してください'); return; }
        const btn = findSubmitButton(form, 'send');
        if (btn && run.clicks < 3) { run.clicks++; saveRun(); clickAndWait(btn); return; }
        advance('uncertain', '送信ボタン不明 or 上限'); return;
      }
      // unknown: 送信後で完了文も無い → 推定完了
      advance('uncertain', '完了文未検出（送信は実行済み）'); return;
    }

    // step === 'navigate'（フォーム初回）
    if (kind !== 'form' && kind !== 'confirm') {
      advance('error', `フォームを検出できません（${kind}）`); return;
    }
    const det = detectFields(form);
    if (!det.length) { advance('error', '入力項目を検出できません'); return; }
    const res = fillForm(det);
    logLine(`   自動入力 ${res.filled}項目 / skip ${res.skipped}: ` + Object.entries(res.summary).map(([k, v]) => `${k}=${v}`).join(', '));

    if (run.mode === 'test') {
      stopForManual(form, `自動入力しました（${res.filled}項目）。内容を確認し、送信ボタンを押してください`);
      return;
    }
    // 本番: 送信/確認ボタンをクリック
    const btn = findSubmitButton(form, 'auto');
    if (!btn) { advance('error', '送信/確認ボタンが見つかりません'); return; }
    run.step = 'submitted'; run.clicks = 1; saveRun();
    logLine(`   ${btn.tagName.toLowerCase()}「${(btn.value || btn.textContent || '').trim().slice(0, 16)}」をクリック`);
    clickAndWait(btn);
  }

  // テストモード: 入力後に停止し、送信ボタンを強調。人が押下→「次の1件へ」で続行
  function stopForManual(form, msg) {
    const btn = findSubmitButton(form, run.step === 'submitted' ? 'send' : 'auto');
    if (btn) {
      try {
        btn.style.outline = '3px solid #f59e0b'; btn.style.outlineOffset = '2px';
        btn.scrollIntoView({ block: 'center', behavior: 'smooth' });
      } catch (e) {}
    }
    recordResult('manual', msg);
    setStatus(`🟡 [${run.idx + 1}/${targets.length}] 手動確認待ち`);
    logLine('   ⏸ ' + msg + ' → 確認したら「次の1件へ」を押してください');
    run.paused = true; saveRun();
    renderRunUI();
  }
  function manualNext() {
    if (!run) return;
    clearMarks(); run.paused = false; saveRun();
    advance(null);  // 結果は stopForManual で manual 記録済み
  }

  function clickAndWait(el) {
    const before = location.href;
    try { el.scrollIntoView({ block: 'center' }); } catch (e) {}
    setTimeout(() => {
      try { el.click(); } catch (e) { logLine('   click失敗: ' + e.message); advance('error', 'クリック失敗'); return; }
      // 遷移しない（AJAX送信）場合に備え、数秒後に同ページを再評価
      setTimeout(() => {
        if (!run || !run.active || run.paused) return;
        if (location.href === before) { processPage(); } // 遷移なし→AJAX結果を判定
      }, 2500);
    }, 120);
  }

  // ── ログ / ステータス ─────────────────────────────────────────────
  function logLine(msg) {
    const l = $('#fs-log'); if (l) { l.textContent += (l.textContent ? '\n' : '') + msg; l.scrollTop = l.scrollHeight; }
  }
  function clearLog() { const l = $('#fs-log'); if (l) l.textContent = ''; }
  function setStatus(s) { const el = $('#fs-status'); if (el) el.textContent = s; }
  function updateLogCount() { const el = $('#fs-log-count'); if (el) el.textContent = `送信ログ ${sendLog.length}件`; }

  // ── 結果CSV ──────────────────────────────────────────────────────
  function downloadLogCsv() {
    if (!sendLog.length) { logLine('⚠ ログがありません'); return; }
    const e = (s) => /[",\n]/.test(s) ? '"' + String(s).replace(/"/g, '""') + '"' : String(s);
    const rows = ['url,status,message,time'];
    for (const r of sendLog) rows.push([e(r.url), e(r.status), e(r.msg || ''), e(new Date(r.ts).toLocaleString('ja-JP'))].join(','));
    const blob = new Blob(['﻿' + rows.join('\r\n')], { type: 'text/csv' });
    const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
    a.download = 'form-send-log.csv'; document.body.appendChild(a); a.click(); a.remove();
  }

  // ── 対象URL取込（Web Scraper と同方式）──
  function parseUrlList(txt) {
    txt = String(txt).trim(); let urls = [];
    if (txt[0] === '{' || txt[0] === '[') {
      try { const o = JSON.parse(txt); urls = Array.isArray(o) ? o : (o.urls || []); } catch (e) { return []; }
    } else {
      urls = txt.split(/\r?\n/).map((line) => {
        if (line[0] === '"') { const m = line.match(/^"((?:[^"]|"")*)"/); return m ? m[1].replace(/""/g, '"') : line; }
        return line.split(',')[0];
      });
    }
    return urls.map((u) => String(u).trim()).filter((u) => /^https?:\/\//i.test(u));
  }
  function importTargets(txt, append) {
    const urls = parseUrlList(txt);
    if (!urls.length) { alert('有効なURL(http/https)がありません'); return; }
    targets = Array.from(new Set(append ? targets.concat(urls) : urls));
    saveTargets(); renderTargets();
    logLine(`⬆ 対象URL ${urls.length}件取込（計${targets.length}件）`);
  }

  // ── UI ────────────────────────────────────────────────────────────
  function buildPanel() {
    const wrap = document.createElement('div');
    wrap.id = PANEL_ID;
    wrap.innerHTML = `
      <div class="fs-head">
        <span class="fs-title">✉ Form Sender</span>
        <span class="fs-grow"></span>
        <span class="fs-host">${esc(location.hostname)}</span>
        <button class="fs-min" id="fs-min" title="最小化">—</button>
      </div>
      <div class="fs-mini" id="fs-mini">✉</div>
      <div class="fs-body">
        <div class="fs-mode">
          <span class="fs-mlabel">モード</span>
          <button class="fs-mbtn" data-mode="test">テスト</button>
          <button class="fs-mbtn" data-mode="prod">本番</button>
        </div>

        <div class="fs-sec" data-sec="run">
          <div class="fs-leg">▶ 実行</div>
          <div class="fs-secbody">
            <button class="fs-run" id="fs-run">▶ 開始</button>
            <div class="fs-row">
              <button class="fs-btn" id="fs-next" style="display:none">▶ 次の1件へ</button>
              <button class="fs-btn" id="fs-pause" style="display:none">⏸ 一時停止</button>
              <button class="fs-btn fs-stop" id="fs-stop" style="display:none">■ 停止</button>
            </div>
            <div class="fs-progress" id="fs-progress"></div>
          </div>
        </div>

        <div class="fs-sec collapsed" data-sec="test">
          <div class="fs-leg">🧪 このページで試す</div>
          <div class="fs-secbody">
            <button class="fs-btn" id="fs-test-fill">このページをテスト入力</button>
            <button class="fs-btn" id="fs-test-detect">項目を判定して表示</button>
            <button class="fs-btn" id="fs-clear-marks">枠をクリア</button>
            <div class="fs-hint">自動判定の精度確認用。実際の送信はしません。</div>
          </div>
        </div>

        <div class="fs-sec collapsed" data-sec="map">
          <div class="fs-leg">🎯 項目を手動指定（このサイト）</div>
          <div class="fs-secbody">
            <div class="fs-row">
              <select id="fs-map-role"></select>
              <button class="fs-btn" id="fs-map-pick">クリックで指定</button>
            </div>
            <div id="fs-map-list" class="fs-maplist"></div>
            <div class="fs-hint">自動判定で拾えない項目だけ補正。ホスト(${esc(location.hostname)})ごとに保存。</div>
          </div>
        </div>

        <div class="fs-sec collapsed" data-sec="values">
          <div class="fs-leg">📝 定型文（全サイト共通）</div>
          <div class="fs-secbody" id="fs-values"></div>
        </div>

        <div class="fs-sec collapsed" data-sec="targets">
          <div class="fs-leg">📋 対象URL <span id="fs-tg-count" class="fs-badge">0件</span></div>
          <div class="fs-secbody">
            <textarea id="fs-tg-input" placeholder="1行1URL / CSV / JSON配列を貼り付け" rows="3"></textarea>
            <div class="fs-row">
              <button class="fs-btn" id="fs-tg-import">取込(置換)</button>
              <button class="fs-btn" id="fs-tg-append">追加</button>
              <label class="fs-btn" style="position:relative;overflow:hidden">ファイル<input type="file" id="fs-tg-file" accept=".csv,.txt,.json" style="position:absolute;inset:0;opacity:0;cursor:pointer"></label>
              <button class="fs-btn fs-stop" id="fs-tg-clear">クリア</button>
            </div>
            <div id="fs-tg-list" class="fs-tglist"></div>
          </div>
        </div>

        <div class="fs-sec collapsed" data-sec="settings">
          <div class="fs-leg">⚙ 設定 / ログ</div>
          <div class="fs-secbody">
            <label class="fs-field">送信間隔(ms)<input type="number" id="fs-delay" min="0" step="500"></label>
            <label class="fs-field">エラー上限<input type="number" id="fs-maxerr" min="0"></label>
            <div class="fs-row">
              <button class="fs-btn" id="fs-log-dl">結果CSV</button>
              <button class="fs-btn fs-stop" id="fs-log-clear">ログ削除</button>
              <span id="fs-log-count" class="fs-hint"></span>
            </div>
          </div>
        </div>

        <button class="fs-logbtn" id="fs-logbtn">▾ ログ</button>
        <pre id="fs-log" class="fs-logbox" style="display:none"></pre>
      </div>
      <div class="fs-foot"><span class="fs-status" id="fs-status">準備完了</span></div>
    `;
    document.body.appendChild(wrap);
    bindPanel();
    renderAll();
  }

  function bindPanel() {
    // セクション開閉
    $$('#' + PANEL_ID + ' .fs-leg').forEach((leg) => leg.addEventListener('click', () => leg.parentElement.classList.toggle('collapsed')));
    $('#fs-min').addEventListener('click', () => $('#' + PANEL_ID).classList.add('minimized'));
    $('#fs-mini').addEventListener('click', () => $('#' + PANEL_ID).classList.remove('minimized'));
    $('#fs-logbtn').addEventListener('click', () => { const l = $('#fs-log'); l.style.display = l.style.display === 'none' ? 'block' : 'none'; });

    // モード
    $$('#' + PANEL_ID + ' .fs-mbtn').forEach((b) => b.addEventListener('click', () => {
      settings.mode = b.dataset.mode === 'prod' ? 'prod' : 'test'; saveSettings(); renderMode();
    }));

    // 実行
    $('#fs-run').addEventListener('click', () => {
      if (settings.mode === 'prod' && !confirm('【本番モード】自動で送信まで実行します。\nテストモードで事前検証済みですか？ 続行しますか？')) return;
      beginRun();
    });
    $('#fs-next').addEventListener('click', manualNext);
    $('#fs-stop').addEventListener('click', stopRun);
    $('#fs-pause').addEventListener('click', () => { if (run) { run.paused = !run.paused; saveRun(); renderRunUI(); setStatus(run.paused ? '一時停止中' : '再開'); if (!run.paused) processPage(); } });

    // テスト
    $('#fs-test-fill').addEventListener('click', () => {
      clearMarks();
      const form = findMainForm(); const det = detectFields(form);
      const res = fillForm(det);
      $('#fs-log').style.display = 'block';
      logLine(`🧪 テスト入力: ${res.filled}項目 / skip ${res.skipped}`);
      Object.entries(res.summary).forEach(([k, v]) => logLine(`   ${k} = ${v}`));
      const btn = findSubmitButton(form, 'auto');
      if (btn) { btn.style.outline = '3px solid #f59e0b'; logLine(`   送信ボタン: 「${(btn.value || btn.textContent || '').trim().slice(0, 20)}」(橙枠)`); }
    });
    $('#fs-test-detect').addEventListener('click', () => {
      clearMarks();
      const form = findMainForm(); const det = detectFields(form);
      $('#fs-log').style.display = 'block';
      logLine(`🔍 判定 ${det.length}項目（form: ${form ? form.tagName.toLowerCase() : 'なし'}）`);
      det.forEach(({ el, role, by }) => {
        try { el.style.outline = '2px solid #2563eb'; } catch (e) {}
        logLine(`   [${by}] ${ROLE_BY_KEY[role] ? ROLE_BY_KEY[role].label : role} ← ${el.nodeName.toLowerCase()}${el.name ? '[name=' + el.name + ']' : el.id ? '#' + el.id : ''}`);
      });
    });
    $('#fs-clear-marks').addEventListener('click', clearMarks);

    // 手動指定
    const roleSel = $('#fs-map-role');
    ROLES.forEach((r) => { const o = document.createElement('option'); o.value = r.key; o.textContent = r.label; roleSel.appendChild(o); });
    $('#fs-map-pick').addEventListener('click', () => {
      const role = roleSel.value;
      startPicker((el) => {
        const sel = buildSelector(el);
        hostMap[role] = sel; saveHostMap(); renderMap();
        logLine(`🎯 ${ROLE_BY_KEY[role].label} → ${sel}`);
      });
    });

    // 対象URL
    $('#fs-tg-import').addEventListener('click', () => importTargets($('#fs-tg-input').value, false));
    $('#fs-tg-append').addEventListener('click', () => importTargets($('#fs-tg-input').value, true));
    $('#fs-tg-clear').addEventListener('click', () => { if (confirm('対象URLを全て削除しますか？')) { targets = []; saveTargets(); renderTargets(); } });
    $('#fs-tg-file').addEventListener('change', (e) => {
      const f = e.target.files[0]; if (!f) return;
      const r = new FileReader(); r.onload = () => importTargets(String(r.result), false); r.readAsText(f);
    });

    // 設定
    $('#fs-delay').addEventListener('change', (e) => { settings.delayMs = Math.max(0, +e.target.value || 0); saveSettings(); });
    $('#fs-maxerr').addEventListener('change', (e) => { settings.maxErrors = Math.max(0, +e.target.value || 0); saveSettings(); });
    $('#fs-log-dl').addEventListener('click', downloadLogCsv);
    $('#fs-log-clear').addEventListener('click', () => { if (confirm('送信ログを削除しますか？')) { sendLog = []; saveLog(); updateLogCount(); } });
  }

  function renderAll() { renderMode(); renderValues(); renderTargets(); renderMap(); renderSettings(); renderRunUI(); updateLogCount(); }
  function renderMode() {
    $$('#' + PANEL_ID + ' .fs-mbtn').forEach((b) => b.classList.toggle('active', (b.dataset.mode === 'prod') === (settings.mode === 'prod')));
    const run = $('#fs-run'); if (run) { run.textContent = settings.mode === 'prod' ? '▶ 開始（本番・自動送信）' : '▶ 開始（テスト・送信は手動）'; run.classList.toggle('fs-prod', settings.mode === 'prod'); }
  }
  function renderValues() {
    const box = $('#fs-values'); if (!box) return; box.innerHTML = '';
    VALUE_FIELDS.forEach((f) => {
      const lab = document.createElement('label'); lab.className = 'fs-field' + (f.area ? ' fs-area' : '');
      lab.innerHTML = `<span>${esc(f.label)}</span>`;
      const inp = f.area ? document.createElement('textarea') : document.createElement('input');
      if (f.area) inp.rows = 4;
      inp.value = values[f.key] || '';
      inp.addEventListener('change', () => { values[f.key] = inp.value; saveValues(); });
      lab.appendChild(inp); box.appendChild(lab);
    });
  }
  function renderTargets() {
    const c = $('#fs-tg-count'); if (c) c.textContent = targets.length + '件';
    const list = $('#fs-tg-list'); if (!list) return;
    list.innerHTML = targets.slice(0, 30).map((u, i) => `<div class="fs-tgitem">${i + 1}. ${esc(u)}</div>`).join('') + (targets.length > 30 ? `<div class="fs-hint">…ほか${targets.length - 30}件</div>` : '');
  }
  function renderMap() {
    const list = $('#fs-map-list'); if (!list) return;
    const ents = Object.entries(hostMap).filter(([, v]) => v);
    if (!ents.length) { list.innerHTML = '<div class="fs-hint">手動指定なし（自動判定のみ）</div>'; return; }
    list.innerHTML = ents.map(([k, v]) => `<div class="fs-mapitem"><b>${esc(ROLE_BY_KEY[k] ? ROLE_BY_KEY[k].label : k)}</b><code>${esc(v)}</code><button data-role="${esc(k)}" class="fs-x">×</button></div>`).join('');
    list.querySelectorAll('.fs-x').forEach((b) => b.addEventListener('click', () => { delete hostMap[b.dataset.role]; saveHostMap(); renderMap(); }));
  }
  function renderSettings() {
    if ($('#fs-delay')) $('#fs-delay').value = settings.delayMs;
    if ($('#fs-maxerr')) $('#fs-maxerr').value = settings.maxErrors;
  }
  function renderRunUI() {
    const active = !!(run && run.active);
    const paused = !!(run && run.paused);
    const set = (id, show) => { const e = $(id); if (e) e.style.display = show ? '' : 'none'; };
    set('#fs-run', !active);
    set('#fs-stop', active);
    set('#fs-pause', active && !paused);
    set('#fs-next', active && paused);
    const prog = $('#fs-progress');
    if (prog) prog.textContent = active ? `[${run.idx + 1}/${targets.length}] ${run.mode === 'test' ? 'テスト' : '本番'}${paused ? ' / ⏸停止中' : ''}` : '';
  }

  function injectStyle() {
    const css = `
#${PANEL_ID}{position:fixed;top:10px;right:10px;width:320px;max-width:calc(100vw - 20px);z-index:2147483645;
  font:12px/1.5 -apple-system,"Hiragino Kaku Gothic ProN",sans-serif;color:#1f2937;background:#fff;border:1px solid #cbd5e1;border-radius:10px;box-shadow:0 8px 30px rgba(0,0,0,.2);overflow:hidden}
#${PANEL_ID} *{box-sizing:border-box}
#${PANEL_ID} .fs-head{display:flex;align-items:center;gap:6px;padding:8px 10px;background:#0f766e;color:#fff}
#${PANEL_ID} .fs-title{font-weight:700}
#${PANEL_ID} .fs-grow{flex:1}
#${PANEL_ID} .fs-host{font-size:10px;color:#bae6e0;max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
#${PANEL_ID} .fs-min{background:#115e59;color:#fff;border:0;width:22px;height:22px;border-radius:5px;cursor:pointer}
#${PANEL_ID} .fs-mini{display:none}
#${PANEL_ID}.minimized{top:auto;bottom:14px;right:14px;width:auto;background:transparent;border:none;box-shadow:none}
#${PANEL_ID}.minimized .fs-head,#${PANEL_ID}.minimized .fs-body,#${PANEL_ID}.minimized .fs-foot{display:none}
#${PANEL_ID}.minimized .fs-mini{display:flex;align-items:center;justify-content:center;width:42px;height:42px;border-radius:50%;background:#0f766e;color:#fff;font-size:18px;cursor:pointer;box-shadow:0 2px 10px rgba(0,0,0,.35)}
#${PANEL_ID} .fs-body{max-height:80vh;overflow-y:auto;padding:8px 10px}
#${PANEL_ID} .fs-mode{display:flex;align-items:center;gap:6px;margin-bottom:8px}
#${PANEL_ID} .fs-mlabel{font-size:10px;font-weight:700;color:#6b7280}
#${PANEL_ID} .fs-mbtn{flex:1;background:#e5e7eb;color:#374151;border:0;padding:6px;border-radius:6px;cursor:pointer;font-weight:700}
#${PANEL_ID} .fs-mbtn.active{background:#0f766e;color:#fff}
#${PANEL_ID} .fs-mbtn[data-mode=prod].active{background:#b91c1c}
#${PANEL_ID} .fs-sec{margin:0 0 6px;border:1px solid #e5e7eb;border-radius:7px;overflow:hidden}
#${PANEL_ID} .fs-leg{padding:7px 9px;background:#f1f5f9;cursor:pointer;font-weight:700;user-select:none}
#${PANEL_ID} .fs-leg:hover{background:#e8edf3}
#${PANEL_ID} .fs-secbody{padding:8px}
#${PANEL_ID} .fs-sec.collapsed .fs-secbody{display:none}
#${PANEL_ID} .fs-badge{font-size:10px;font-weight:600;color:#0f766e;margin-left:4px}
#${PANEL_ID} .fs-row{display:flex;flex-wrap:wrap;gap:5px;margin-top:6px}
#${PANEL_ID} .fs-btn{background:#475569;color:#fff;border:0;padding:6px 10px;border-radius:6px;cursor:pointer;font-size:11px}
#${PANEL_ID} .fs-btn:hover{background:#334155}
#${PANEL_ID} .fs-stop{background:#b91c1c}#${PANEL_ID} .fs-stop:hover{background:#991b1b}
#${PANEL_ID} .fs-run{width:100%;background:#0f766e;color:#fff;border:0;padding:10px;border-radius:7px;cursor:pointer;font-weight:700;font-size:13px}
#${PANEL_ID} .fs-run:hover{background:#115e59}
#${PANEL_ID} .fs-run.fs-prod{background:#b91c1c}#${PANEL_ID} .fs-run.fs-prod:hover{background:#991b1b}
#${PANEL_ID} .fs-progress{margin-top:6px;font-size:11px;color:#0f766e;font-weight:700}
#${PANEL_ID} .fs-hint{font-size:10px;color:#9ca3af;margin-top:5px}
#${PANEL_ID} .fs-field{display:flex;flex-direction:column;gap:2px;margin:5px 0;font-size:10px;color:#6b7280}
#${PANEL_ID} .fs-field input,#${PANEL_ID} .fs-field textarea,#${PANEL_ID} textarea,#${PANEL_ID} select,#${PANEL_ID} input[type=number]{width:100%;border:1px solid #cbd5e1;border-radius:5px;padding:4px 6px;font:inherit;color:#1f2937}
#${PANEL_ID} .fs-tglist,#${PANEL_ID} .fs-maplist{margin-top:6px;max-height:140px;overflow:auto;font-size:10px}
#${PANEL_ID} .fs-tgitem{padding:2px 0;border-bottom:1px solid #f1f5f9;word-break:break-all}
#${PANEL_ID} .fs-mapitem{display:flex;align-items:center;gap:5px;padding:3px 0;border-bottom:1px solid #f1f5f9}
#${PANEL_ID} .fs-mapitem code{flex:1;background:#f1f5f9;padding:1px 4px;border-radius:3px;word-break:break-all;font-size:9px}
#${PANEL_ID} .fs-x{background:#e5e7eb;border:0;border-radius:4px;width:18px;height:18px;cursor:pointer}
#${PANEL_ID} .fs-logbtn{width:100%;text-align:left;background:transparent;border:0;color:#6b7280;cursor:pointer;padding:4px 0;font:inherit}
#${PANEL_ID} .fs-logbox{max-height:160px;overflow:auto;background:#0f172a;color:#cbd5e1;font:11px/1.4 monospace;padding:6px;border-radius:6px;white-space:pre-wrap;margin:0}
#${PANEL_ID} .fs-foot{padding:5px 10px;background:#e5e7eb;border-top:1px solid #cbd5e1}
#${PANEL_ID} .fs-status{font-size:11px;font-weight:600;color:#374151}
body.fs-picking,body.fs-picking *{cursor:crosshair !important}
#fs-picker-tip{position:fixed;z-index:2147483647;background:#1f2937;color:#fff;padding:4px 8px;border-radius:5px;font:12px sans-serif;pointer-events:none}
`;
    const style = document.createElement('style'); style.textContent = css; document.head.appendChild(style);
  }

  // ── 起動 ──────────────────────────────────────────────────────────
  injectStyle();
  buildPanel();

  // 実行中なら、この（遷移後の）ページで自動再開
  (function resumeIfActive() {
    run = jget(K_RUN, null);
    if (!run || !run.active) { run = null; return; }
    // 古い取り残し状態（10分以上）は無効化
    if (run.ts && (Date.now() - run.ts) > 600000) { jdel(K_RUN); run = null; return; }
    renderRunUI();
    if (run.paused) { setStatus('⏸ 手動確認待ち（「次の1件へ」で続行）'); return; }
    logLine(`↻ 再開 [${run.idx + 1}/${targets.length}] step=${run.step}`);
    setTimeout(processPage, 800); // ページ描画を待つ
  })();
})();
