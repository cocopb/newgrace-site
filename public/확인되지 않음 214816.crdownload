// 기도 요청 전달: 홈페이지 폼 → (이 함수) → 구글 Apps Script → 구글 시트 저장 + 메일 알림
// Cloudflare 환경 변수(보안 비밀)로 두 값을 넣어야 동작해요.
//   PRAYER_URL   : Apps Script 웹 앱 URL (https://script.google.com/macros/s/.../exec)
//   PRAYER_TOKEN : Apps Script 코드의 TOKEN 과 똑같은 값
// 이 두 값은 GitHub 코드에 넣지 않아요. 그래서 Apps Script 주소가 외부에 드러나지 않아요.

const MAX_NAME = 40;
const MAX_BODY = 2000;

function json(obj, status) {
  return new Response(JSON.stringify(obj), {
    status: status || 200,
    headers: { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' },
  });
}

export async function onRequestPost({ request, env }) {
  if (!env.PRAYER_URL || !env.PRAYER_TOKEN) return json({ ok: false, error: 'not_configured' }, 503);

  // 우리 사이트에서 보낸 요청만 받기
  const origin = request.headers.get('origin');
  if (origin) {
    try {
      if (new URL(origin).host !== new URL(request.url).host) return json({ ok: false, error: 'forbidden' }, 403);
    } catch (e) {
      return json({ ok: false, error: 'forbidden' }, 403);
    }
  }

  let d;
  try { d = await request.json(); } catch (e) { return json({ ok: false, error: 'bad_request' }, 400); }
  if (!d || typeof d !== 'object') return json({ ok: false, error: 'bad_request' }, 400);

  // 스팸 로봇 걸러내기: 숨은 칸이 채워졌거나, 화면을 연 지 3초도 안 돼서 보낸 경우 (조용히 성공처럼 응답)
  if (d.website) return json({ ok: true });
  if (typeof d.elapsed === 'number' && d.elapsed < 3000) return json({ ok: true });

  const name = String(d.name || '').trim().slice(0, MAX_NAME);
  const body = String(d.body || '').trim().slice(0, MAX_BODY);
  if (!name || !body) return json({ ok: false, error: 'empty' }, 400);

  try {
    const r = await fetch(env.PRAYER_URL.trim(), {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ token: env.PRAYER_TOKEN.trim(), name: name, body: body }),
      redirect: 'follow',
    });
    const text = await r.text();
    let res = null;
    try { res = JSON.parse(text); } catch (e) {}
    if (res && res.ok) return json({ ok: true });
    return json({ ok: false, error: (res && res.error) || 'upstream' }, 502);
  } catch (e) {
    return json({ ok: false, error: 'upstream' }, 502);
  }
}

// 점검용: 브라우저 주소창에 /api/prayer?check=1 을 열면 어디가 막혔는지 알려줘요 (기도 내용은 저장하지 않음)
export async function onRequestGet({ request, env }) {
  if (!new URL(request.url).searchParams.has('check')) return json({ ok: false, error: 'method_not_allowed' }, 405);
  const r = { 함수: '설치됨', PRAYER_URL: env.PRAYER_URL ? '있음' : '없음', PRAYER_TOKEN: env.PRAYER_TOKEN ? '있음' : '없음' };
  if (env.PRAYER_URL) {
    r.주소_모양 = /^https:\/\/script\.google\.com\/macros\/s\/[^/]+\/exec$/.test(env.PRAYER_URL.trim()) ? '맞음' : '이상함 (…/exec 로 끝나야 해요)';
  }
  if (env.PRAYER_URL && env.PRAYER_TOKEN) {
    try {
      const res = await fetch(env.PRAYER_URL.trim(), {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ token: env.PRAYER_TOKEN.trim(), name: '', body: '' }), // 빈 요청: 시트에 아무것도 안 남아요
        redirect: 'follow',
      });
      const text = await res.text();
      let d = null;
      try { d = JSON.parse(text); } catch (e) {}
      if (d && d.error === 'empty') r.구글_연결 = '정상 (토큰도 맞음)';
      else if (d && d.error === 'unauthorized') r.구글_연결 = '토큰이 달라요 (Cloudflare PRAYER_TOKEN 과 Apps Script TOKEN 비교)';
      else if (d) r.구글_연결 = '응답은 왔지만 예상과 달라요: ' + JSON.stringify(d).slice(0, 120);
      else r.구글_연결 = '구글이 JSON 대신 다른 화면을 줬어요 (HTTP ' + res.status + '). 배포의 액세스 권한이 「모든 사용자」인지 확인';
    } catch (e) {
      r.구글_연결 = '구글 주소에 접속 실패: ' + String(e).slice(0, 120);
    }
  }
  return json(r);
}

export function onRequest() {
  return json({ ok: false, error: 'method_not_allowed' }, 405);
}
