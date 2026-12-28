// 萬春戲院：現在有幾位觀眾、第幾位觀眾、舊票根、青澳論壇、排行榜、意見單、玩家攻略、卡關求救
import { DurableObject } from 'cloudflare:workers';

// 擋下來的字。比對前會先把全形、空白、標點、零寬字拿掉，簡體也一起比。
const DIRTY = `幹你娘 幹妳娘 幹您娘 幹你媽 幹你老 幹你全家 干你娘 干妳娘 干你妈 干你全家 gan你娘 ㄍ你娘 g你娘 赣你娘 贛你娘 賽你娘 塞你娘 操你媽 操你妈 操妳媽 操他媽 操他妈 操你全家 草你媽 草你妈 草他媽 草泥馬 草泥马 肏 日你媽 日你妈 你媽逼 你妈逼 你媽b 你妈b 去你媽的 去你妈的 你他媽 你他妈 妳他媽 媽的智障 妈的智障 尼瑪 尼玛 雞巴 鸡巴 雞掰 鸡掰 機掰 机掰 機八 機巴 懶叫 屌你 傻逼 傻屄 傻比 傻b 煞筆 煞笔 沙逼 屄 婊子 賤人 贱人 賤貨 贱货 破麻 臭婊 你去死 妳去死 快去死 給我去死 给我去死 死全家 全家死光 王八蛋 狗娘養 狗娘养 雜種 杂种 腦殘 脑残 智障 低能兒 低能儿 廢物作者 废物作者 強姦 强奸 強暴你 约炮 約炮 做愛 做爱 打炮 口交 肛交 自慰 裸聊 色情 av女優 成人片 nmsl cnm wcnm tmd g8 sb fuck fxck fuk shit bitch asshole motherfucker dick pussy cunt nigger nigga faggot retard ㄍㄋㄋ ㄐㄅ`.split(/\s+/);
const ADS = `微信號 微信号 掃碼領 扫码领 點擊領取 点击领取 點我領 点我领 免費領 免费领 買一送一 买一送一 限時優惠 限时优惠 折扣碼 折扣码 優惠碼 优惠码 全網最低 全网最低 代儲 代储 代練 代练 刷單 刷单 兼職日 兼职日 日賺 日赚 穩賺 稳赚 投資群 投资群 飆股 博彩 娛樂城 娱乐城 百家樂 百家乐 真人荷官 低息貸款 低息贷款 借錢找 借钱找 出售帳號 出售账号 私訊我買 私讯我买 私我買 私我买 主頁有連結 主页有链接 主頁有链接 discordgg`.split(/\s+/);
const ZW = /[\u200b-\u200f\u2060-\u206f\ufeff\ufe0f]/g;
const flat = s => s.normalize('NFKC').toLowerCase().replace(ZW, '').replace(/[\s\p{P}\p{S}]/gu, '');
const NUM = { '〇': 0, '零': 0, '○': 0, '一': 1, '二': 2, '三': 3, '四': 4, '五': 5, '六': 6, '七': 7, '八': 8, '九': 9 };
const TLD = '(?:com|net|org|cn|tw|io|cc|top|xyz|me|gg|shop|vip|app|site|club|info|tv|link|ly|co|dev|online|store)(?![a-z])';
const WHO = '(?:賴|赖|line|ㄌㄞˋ?|微信|威信|薇信|徽信|vx|wx|v信|qq|ig|tg|電報|电报|telegram|whatsapp|discord|dc)';
function check(text) {
  const n = text.normalize('NFKC').toLowerCase().replace(ZW, ''), f = flat(text).replace(/([叫當当看])做[愛爱]/g, '$1');
  // 網址：正常寫、拆開寫、用「點」寫
  const url = n.replace(/(?<![a-z0-9])(?:[a-z0-9.](?:\s+|[*_-])){2,}[a-z0-9](?![a-z0-9])/g, x => x.replace(/[\s*_-]/g, '')).replace(/\s*[[(（【{]?\s*(?:dot|點|点|。)\s*[\])）】}]?\s*(?=[a-z])/g, '.');
  if (/https?:|www\.|:\/\//.test(url) || new RegExp('[a-z0-9-]{2,}\\s*\\.\\s*' + TLD).test(url)) return 'ad';
  // 手機號碼（帶子編號、密碼不算）
  const d = n.replace(/[〇零○一二三四五六七八九]{8,}/g, x => [...x].map(c => NUM[c]).join('')).replace(/(?:編號|编号|密碼|密码|帶號|带号|票號|票号)\D{0,3}[\d\s-]+/g, ' ');
  if (/(?<![\d])(?:09\d{2}[\s-]?\d{3}[\s-]?\d{3}|1[3-9]\d[\s-]?\d{4}[\s-]?\d{4})(?!\d)|\+\d{2,3}[\s-]?\d{6,}/.test(d)) return 'ad';
  // 留聯絡方式：軟體名字旁邊跟著一組帳號，或直接叫人「加我」
  if (new RegExp('(?<![a-z])' + WHO + '(?![a-z])[^a-z0-9]{0,6}(?=[a-z0-9_.-]*[a-z_])[a-z0-9_.-]{4,}').test(n) || new RegExp(WHO + '(?:id|群|號|号)?[^a-z0-9]{0,4}\\d{6,}').test(n)) return 'ad';
  if (new RegExp('(?:加|\\+)(?:我|個|个|一下)?(?:的)?(?:賴|赖|line|ㄌㄞ|微信|威信|薇信|vx|wx|v信)(?:id|群|領|领|好友|[a-z0-9_]{4,})').test(n.replace(/\s/g, '')) || new RegExp('我(?:的)?' + WHO + '(?:id)?(?:是|:)').test(f) || new RegExp('加我(?:的)?' + WHO).test(f)) return 'ad';
  if (ADS.some(w => f.includes(flat(w)))) return 'ad';
  const words = new Set(n.match(/[a-z0-9]+/g) || []), joined = (n.match(/(?<![a-z])[a-z](?:[\s.*_-]+[a-z](?![a-z]))+/g) || []).map(x => x.replace(/[^a-z]/g, ''));
  if (DIRTY.some(w => /^[a-z0-9]+$/.test(w) ? words.has(w) || w.length > 3 && (words.has(w + 's') || words.has(w + 'ing')) || joined.includes(w) : f.includes(w))) return 'dirty';
  return '';
}
// 卡關求救的回覆：對方還沒看完，這些字一出現就是爆雷
const SPOIL = /周家[寬宽]|[阿小家][寬宽](?:其實|其实)?[是就]|主角[是就叫姓].|[兇凶]手[是就叫=]|(?:是|就是)[兇凶]手|真[結结]局|二周目|再[過过]一天|[紅红]票|胎(?!哥|記|记)|(?:媽媽|妈妈|媽|妈|的)肚子|肚子[裡里]|子[宮宫]|羊水|[臍脐][帶带]|[嬰婴][兒儿]|[沒没](?:有)?(?:被)?(?:出生|生下)|出生[前以]|[懷怀]孕|流[產产]|[剖破]腹/;
// 換個說法講結局的：你就是八號、剪票的是你媽、早就死了、看到最後會哭
const YOU = '(?:你|妳|主角)', EIGHT = '(?:八[號号]|8[號号]|118|十一排八)', SPOIL2 = new RegExp([
  YOU + '(?:其實|其实|根本|自己|本來|本来|本人|應該|应该)?就?(?:是|=)(?:那個|那个|那位|十一排)?' + EIGHT + '(?!椅|座|票|的票|的椅|的座)', EIGHT + '(?:那個人|那个人|先生)?(?:其實|其实)?就?(?:是|=)(?:' + YOU + '|自己)',
  '剪票.{0,8}(?:是|=).{0,5}(?:媽|妈|母|娘)', '(?:跟|和|與|与)' + YOU + '?(?:的)?(?:媽|妈|母).{0,3}有[關关]', '(?:媽媽?|妈妈?|母親|母亲).{0,8}(?:等' + YOU + '|生' + YOU + ')',
  YOU + '.{0,6}(?:掛了|挂了|死了|死掉|早就死|已經死|已经死|是鬼|鬼魂|亡魂|[靈灵]魂|幽[靈灵])', '鬼的?[視视]角', '(?:看不到|看不見|看不见|看得到|看得見|看得见)' + YOU + '(?!的)', YOU + '.{0,6}[沒没]有?名字',
  '周[慶庆]和.{0,12}(?:兄弟|哥哥|弟弟)', YOU + '.{0,8}(?:兄弟|哥哥|弟弟)', '[結结]局', '看到最[後后]', '最[後后](?:一?段|那段|一幕|[醫医]院|一[張张]票)', '好哭|[會会]哭|哭死|哭爆|催[淚泪]|[衛卫]生[紙纸]', '姓周.{0,10}' + YOU, '投胎|投錯胎', '(?:整個|整个)?(?:鎮|镇)(?:上)?.{0,6}(?:都是|不存在|是假)', '(?:都是|全是)假的|根本不存在|[沒没]有(?:這個|这个)人',
].join('|'));
// 後面的場才會出現的人和事：對還沒走到的人講，就是爆雷。[從第幾場起可以講, 字]
const LATER = [[6, '阿蓮|阿莲'], [10, '來不及啦|来不及啦|催[車车]'], [12, '請辭|请辞|[辭辞]呈|答[錄录]機|答录机'], [13, '借人'], [15, '皮[夾夹]|筆錄|笔录|[沒没]有?回[話话]|[沒没]氣|没气|[斷断]氣|断气|早就[沒没走死]|已經走|已经走|不對勁|不对劲'], [16, '林松源'], [17, '剪票[鉗钳]'], [18, '[悶闷]死|白布|認罪|认罪|自首|六百|碎[紙纸]|[紅红][磚砖][棧栈]|分局'], [20, '[配錄录]的那卷|自己配的|我配的'], [21, '[圓圆][鏡镜]'], [22, '重拍|沙沙[聲声]|小白'], [23, '病[歷历]|掛[號号]袋|挂号袋|兔子|小小的耳朵'], [24, '預產期|预产期']].map(([n, r]) => [n, new RegExp(r)]);
const spoil = (t, n = 0) => {
  const f = flat(String(t || '')).replace(/[輪轮]胎|胎痕|胎印|胎紋|胎纹/g, '');
  return SPOIL.test(f) || SPOIL2.test(f) || n && LATER.some(([k, r]) => n < k && r.test(f)) ? 1 : 0;
};
// 回卡關的人用整句英文或注音，是繞過上面那幾條最方便的路，對方也看不懂
const foreign = t => { const s = String(t || '').normalize('NFKC'); return (s.match(/[a-z]/gi) || []).length >= 12 || (s.match(/[\u3105-\u312f]/g) || []).length >= 3 ? 1 : 0 };
// 名字比對用：長得像、唸起來像的都當成同一個
const LOOK = { '剋': '克', '尅': '克', 'カ': '力', '巧': '巧', '宽': '寬', '寛': '寬', '週': '周', '洲': '周', '賙': '周', '萬': '万', '戲': '戏', '戯': '戏', '員': '员', '著': '者', '著作': '作者', '㐅': '克' };
const norm = n => [...flat(String(n || '')).replace(/兙/g, '克')].map(c => LOOK[c] || c).join('');
const OURS = /巧克力|q[iy]ao?k[eo]li|chiaokeli|chocol|周家寬|zhoujiakuan|作者|author|管理员|admin|客服|官方|万春|青澳|弟弟本人|主角/;
function okName(raw) {
  const n = String(raw || '').normalize('NFKC').replace(/[\u0000-\u001f\u200b-\u200f\u2028-\u202e\u2060-\u206f\ufeff]/g, '').replace(/\s+/g, ' ').trim();
  if (!n) return { ok: 1, name: '' };
  if ([...n].length > 10) return { why: 'long' };
  if (OURS.test(norm(n)) || !norm(n)) return { why: 'taken' };
  if (check(n)) return { why: 'dirty' };
  return { ok: 1, name: n, norm: norm(n) };
}

const DESK = `<!doctype html><html lang="zh-Hant"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="robots" content="noindex"><title>巧克力的櫃台</title>
<style>*{box-sizing:border-box}body{margin:0;background:#2a120c;color:#3b2319;font:18px/1.65 "Noto Serif TC","Songti TC",serif}main{max-width:720px;margin:0 auto;padding:16px 14px 60px}section{background:#eadfc5;border:1px solid #6d3b28;padding:16px 18px;margin:0 0 14px}h1{color:#ffe9c6;font-size:26px;margin:8px 0 14px}h2{font-size:20px;margin:0 0 8px;color:#6b1f18}input{width:100%;min-height:50px;font:18px serif;padding:8px 12px;border:1px solid #9a5a40;background:#f7efdc;color:#2e1810}button{min-height:46px;padding:6px 16px;font:bold 17px serif;border:1px solid #6d2a1f;background:#f5ecd8;color:#6d2a1f;margin:8px 8px 0 0}button.m{background:#7a261c;color:#fff3d6}p{margin:0 0 8px}.n{font-size:34px;font-weight:700;color:#421d14}.r{border-top:1px solid #c9a983;padding:10px 0}.r small{color:#7a4632}.r p{white-space:pre-wrap;overflow-wrap:anywhere;margin:2px 0}#say{color:#9b2318;font-weight:700}[hidden]{display:none!important}</style>
<main><h1>巧克力的櫃台</h1>
<section id="a"><h2 id="at">　</h2><p id="ah"></p><input id="k" type="password" autocomplete="current-password" aria-label="暗號"><button class="m" id="go">進去</button><p id="say" role="status"></p></section>
<div id="b" hidden><section><h2>現在</h2><p>場內 <span class="n" id="now"></span> 位，累積 <span class="n" id="all"></span> 位</p><button id="re">重新看一次</button></section>
<section><h2>大家從哪個網站進來</h2><div id="hosts"></div></section>
<section><h2>被檢舉的</h2><div id="fl"></div></section>
<section><h2>最近的留言</h2><div id="ps"></div></section>
<section><h2>卡關求救</h2><p>有人說爆雷或檢舉的排最前面。</p><div id="xs"></div></section>
<section><h2>意見單</h2><p id="avg"></p><div id="rv"></div></section>
<section><h2>玩家攻略</h2><div id="gd"></div></section>
<section><h2>排行榜</h2><div id="sc"></div></section>
<section><h2>正式開演前清場</h2><p>留言、號碼、人數、意見單、攻略、排行榜全部清掉，下一個進來的人就是第 1 位。清掉就找不回來。</p><input id="sure" placeholder="要清的話，在這裡打「清場」" aria-label="打清場兩個字"><button id="cl">清場</button></section></div></main>
<script>
const $=i=>document.getElementById(i);let set=false,key='';
const E=s=>{const d=document.createElement('i');d.textContent=s;return d.innerHTML},T=t=>new Date(t).toLocaleString('zh-TW',{hour12:false,month:'numeric',day:'numeric',hour:'2-digit',minute:'2-digit'});
const WHY={short:'暗號最少 8 個字。',have:'暗號已經設過了，直接用那組進來。',key:'暗號不對。',tries:'試太多次了，一個小時後再來。'};
const ask=async o=>(await fetch('/desk/do',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({key,...o})})).json();
const A=a=>{if(!a)return '';const [k,s]=a.split('|'),[n,i]=k.split('.');let m=1;const L=s?s.split(',').map(x=>{const q=[];for(let j=1;j<x.length;j+=4)q.push([parseInt(x.slice(j,j+2),36),parseInt(x.slice(j+2,j+4),36)]);for(const v of q)m=Math.max(m,v[1]);return q}):[];return '<br><small>貼了第 '+(n==25?'（看完才有）':n+' 場')+'的圖，下面是他畫的（沒有底圖）</small><br><svg viewBox="0 0 400 '+(m+20)+'" style="width:200px;max-height:300px;background:#fffdf5;border:1px solid #c9a983">'+L.map(q=>'<polyline fill="none" stroke="#c8281c" stroke-width="6" points="'+q.map(v=>v.join(',')).join(' ')+'"/>').join('')+'</svg>'};
const row=(p,f)=>'<div class="r"><small>'+E(p.boss?'巧克力':(p.name||'周家寬')+' '+p.tag)+'　'+T(p.t)+(f?'　檢舉 '+p.n+' 次':'')+(p.hide?'　先收起來了':'')+'</small><p>'+E(p.text)+(p.pic?'　（貼圖 '+p.pic+'）':'')+A(p.art)+'</p>'+(f?'<button data-do="keep" data-id="'+p.id+'">沒問題，留著</button>':'')+'<button data-do="del" data-id="'+p.id+'">刪掉</button>'+(p.boss?'':'<button data-do="mute" data-on="'+(p.mute?0:1)+'" data-id="'+p.id+'">'+(p.mute?'讓他說話':'不讓他再留言')+'</button>')+'</div>';
function show(r){if(!r.ok){$('say').textContent=WHY[r.why]||'沒連上，再按一次。';return}$('a').hidden=true;$('b').hidden=false;$('now').textContent=r.now;$('all').textContent=r.all;$('hosts').innerHTML=r.hosts.map(h=>'<div class="r">'+E(h.h)+'　<b>'+h.n+'</b> 位<br><small>第一次 '+T(h.first)+'，最近 '+T(h.last)+'</small></div>').join('')||'還沒有人進來。';$('fl').innerHTML=r.flagged.map(p=>row(p,1)).join('')||'沒有。';const N=p=>E((p.name||'周家寬')+' '+p.tag),M=m=>m==='guide'?'引導':'推理';
$('avg').textContent=r.stars.n?'收到 '+r.stars.n+' 張'+(r.stars.avg?'，平均 '+r.stars.avg+' 顆星':''):'還沒有人寫。';
$('rv').innerHTML=r.reviews.map(p=>'<div class="r"><small>'+N(p)+'　'+M(p.mode)+'　'+T(p.t)+'</small><p>'+(p.stars?'★ '+p.stars+'　':'')+E(p.words)+(p.pic?'　（貼圖 '+p.pic+'）':'')+'</p></div>').join('');
$('gd').innerHTML=r.guides.map(g=>'<div class="r"><small>'+N(g)+'　寫了 '+g.n+' 場，救了 '+g.helped+' 個人'+(g.f?'　檢舉 '+g.f+' 次':'')+(g.hide?'　先收起來了':'')+'</small><details><summary>打開看</summary><p>'+Object.entries(JSON.parse(g.cells)).map(([k,v])=>'第 '+k+' 場：'+E(v)+A(JSON.parse(g.arts||'{}')[k])).join('<br>')+'</p></details>'+(g.f?'<button data-do="gkeep" data-id="'+g.id+'">沒問題，留著</button>':'')+'<button data-do="gdel" data-id="'+g.id+'">刪掉</button></div>').join('')||'還沒有人寫。';
$('sc').innerHTML=r.scores.map(p=>'<div class="r">'+p.score+' 分　'+N(p)+'　<small>'+M(p.mode)+(p.secs?'　'+Math.round(p.secs/60)+' 分鐘':'')+'</small> <button data-do="sdel" data-id="'+p.tag+'/'+p.mode+'">拿掉</button></div>').join('')||'還沒有成績。';
$('xs').innerHTML=r.sos.map(p=>'<div class="r"><small>第 '+p.n+' 場　'+(p.id[0]==='a'?'問':'回')+'　'+E(p.boss?'巧克力':(p.name||'劇院友友')+' '+p.tag)+'　'+T(p.t)+(p.boom?'　'+p.boom+' 個人說爆雷':'')+(p.f>p.boom?'　檢舉 '+(p.f-p.boom)+' 次':'')+(p.done?'　解開了':'')+(p.hide?'　先收起來了':'')+'</small><p>'+E(p.text)+A(p.art)+'</p>'+(p.f?'<button data-do="xkeep" data-id="'+p.id+'">沒問題，留著</button>':'')+'<button data-do="xdel" data-id="'+p.id+'">刪掉</button>'+(p.boss?'':'<button data-do="xmute" data-on="'+(p.mute?0:1)+'" data-id="'+p.id+'">'+(p.mute?'讓他說話':'不讓他再留言')+'</button>')+'</div>').join('')||'還沒有人求救。';
$('ps').innerHTML=r.posts.map(p=>row(p)).join('')||'還沒有人留言。'}
ask({do:'state'}).then(r=>{set=r.set;$('at').textContent=set?'輸入妳的暗號':'第一次來，先設一組暗號';$('ah').textContent=set?'':'最少 8 個字，中文也可以，不要跟別的密碼一樣。設好以後戲院才會開門。';$('go').textContent=set?'進去':'就用這組'});
$('go').onclick=async()=>{key=$('k').value;$('go').disabled=true;try{if(!set){const r=await ask({do:'set'});if(!r.ok){show(r);return}set=true}show(await ask({do:'look'}))}catch(e){show({})}finally{$('go').disabled=false}};
$('k').onkeydown=e=>{if(e.key==='Enter'&&!e.isComposing)$('go').click()};
$('re').onclick=async()=>show(await ask({do:'look'}));
document.body.onclick=async e=>{const b=e.target.closest('[data-do]');if(b){b.disabled=true;show(await ask({do:b.dataset.do,id:isNaN(b.dataset.id)?b.dataset.id:+b.dataset.id,on:+b.dataset.on}))}};
$('cl').onclick=async()=>{const v=$('sure').value.trim();if(v!=='清場')return void($('sure').value='',$('sure').placeholder='要先打「清場」兩個字');show(await ask({do:'clear',sure:v}));$('sure').value=''};
</script>`;


const CORS = { 'access-control-allow-origin': '*', 'access-control-allow-headers': 'content-type', 'cache-control': 'no-store' };
const json = (o, more) => new Response(JSON.stringify(o), { headers: { 'content-type': 'application/json;charset=utf-8', ...CORS, ...more } });
const hex = b => [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, '0')).join('');
const sha = async s => hex(await crypto.subtle.digest('SHA-256', new TextEncoder().encode(s)));
const ABC = '23456789ACDEFGHJKLMNPQRTUVWXYZ';
const rand = n => { let o = ''; while (o.length < n) for (const x of crypto.getRandomValues(new Uint8Array(n * 2))) if (x < 240 && o.length < n) o += ABC[x % 30]; return o };
const slow = async (pw, salt) => hex(await crypto.subtle.deriveBits({ name: 'PBKDF2', hash: 'SHA-256', salt: new TextEncoder().encode(salt), iterations: 60000 }, await crypto.subtle.importKey('raw', new TextEncoder().encode(pw), 'PBKDF2', false, ['deriveBits']), 256));
const hostOf = u => { try { return new URL(u).hostname.slice(0, 80) } catch { return '' } };
const KEEP = 400, PAGE = 40, HIDE = 3;
const tidy = x => String(x || '').replace(/[\u0000-\u0009\u000b-\u001f\u200b-\u200f\u2028-\u202e\u2060-\u206f\ufeff]/g, '').replace(/\n{3,}/g, '\n\n').trim();
// 圈圖：只收「哪一場的哪一張」和筆畫，不收圖檔。25＝看完才有的圖。top＝最多到第幾場的圖
const artOf = (x, top) => { x = String(x || ''); if (!x) return ''; const m = x.length < 1900 && x.match(/^(\d{1,2})\.[a-z0-9]{1,12}\|((?:p(?:[0-9a-z]{4}){2,60}|a(?:[0-9a-z]{4}){2})(?:,(?:p(?:[0-9a-z]{4}){2,60}|a(?:[0-9a-z]{4}){2})){0,11})?$/); return m && +m[1] >= 1 && +m[1] <= top ? x : null };

export default {
  async fetch(req, env) {
    const u = new URL(req.url);
    if (req.method === 'OPTIONS') return new Response(null, { headers: CORS });
    const hall = env.HALL.get(env.HALL.idFromName('wanchun'));
    // 連不上即時的人看這份：半小時換一次
    if (u.pathname === '/copy') {
      const c = caches.default, k = new Request(u.origin + '/copy');
      let r = await c.match(k);
      if (!r) { r = await hall.fetch(new Request(u.origin + '/copy')); r = new Response(r.body, r); r.headers.set('cache-control', 'public,max-age=1800'); await c.put(k, r.clone()) }
      return r;
    }
    if (u.pathname === '/desk') return new Response(DESK, { headers: { 'content-type': 'text/html;charset=utf-8', 'cache-control': 'no-store', 'referrer-policy': 'no-referrer', 'x-frame-options': 'DENY' } });
    if (u.pathname === '/ws' || u.pathname === '/desk/do') return hall.fetch(req);
    if (u.pathname === '/') return new Response('萬春戲院　開著', { headers: { 'content-type': 'text/plain;charset=utf-8', ...CORS } });
    return new Response('沒有這一廳', { status: 404 });
  }
};

export class Hall extends DurableObject {
  constructor(ctx, env) {
    super(ctx, env);
    this.sql = ctx.storage.sql;
    this.hit = new Map(); this.said = 0; this.timer = 0;
    this.sql.exec(`
      CREATE TABLE IF NOT EXISTS conf(k TEXT PRIMARY KEY, v TEXT);
      CREATE TABLE IF NOT EXISTS seat(no INTEGER PRIMARY KEY, stub TEXT NOT NULL, t INTEGER);
      CREATE TABLE IF NOT EXISTS dev(id TEXT PRIMARY KEY, no INTEGER, name TEXT DEFAULT '', tag TEXT UNIQUE, boss INTEGER DEFAULT 0, mute INTEGER DEFAULT 0, host TEXT, t INTEGER, norm TEXT DEFAULT '', at INTEGER DEFAULT 0);
      CREATE INDEX IF NOT EXISTS dev_no ON dev(no);
      CREATE INDEX IF NOT EXISTS dev_norm ON dev(norm);
      CREATE TABLE IF NOT EXISTS post(id INTEGER PRIMARY KEY AUTOINCREMENT, dev TEXT, text TEXT, pic INTEGER, t INTEGER, hide INTEGER DEFAULT 0, mid TEXT, art TEXT DEFAULT '', UNIQUE(dev, mid));
      CREATE TABLE IF NOT EXISTS flag(post INTEGER, dev TEXT, PRIMARY KEY(post, dev));
      CREATE TABLE IF NOT EXISTS score(dev TEXT, mode TEXT, run TEXT, score INTEGER, secs INTEGER, t INTEGER, PRIMARY KEY(dev, mode));
      CREATE INDEX IF NOT EXISTS score_top ON score(mode, score DESC, secs);
      CREATE TABLE IF NOT EXISTS review(dev TEXT PRIMARY KEY, stars REAL, words TEXT, pic INTEGER, mode TEXT, t INTEGER);
      CREATE TABLE IF NOT EXISTS guide(id INTEGER PRIMARY KEY AUTOINCREMENT, dev TEXT UNIQUE, cells TEXT, n INTEGER, helped INTEGER DEFAULT 0, hide INTEGER DEFAULT 0, t INTEGER, arts TEXT DEFAULT '{}');
      CREATE TABLE IF NOT EXISTS thanks(guide INTEGER, dev TEXT, PRIMARY KEY(guide, dev));
      CREATE TABLE IF NOT EXISTS gflag(guide INTEGER, dev TEXT, PRIMARY KEY(guide, dev));
      CREATE TABLE IF NOT EXISTS ask(id INTEGER PRIMARY KEY AUTOINCREMENT, dev TEXT, n INTEGER, text TEXT, art TEXT, t INTEGER, hide INTEGER DEFAULT 0, done INTEGER DEFAULT 0, seen INTEGER DEFAULT 0, mid TEXT, UNIQUE(dev, mid));
      CREATE INDEX IF NOT EXISTS ask_n ON ask(n, id);
      CREATE TABLE IF NOT EXISTS reply(id INTEGER PRIMARY KEY AUTOINCREMENT, ask INTEGER, dev TEXT, text TEXT, art TEXT, t INTEGER, hide INTEGER DEFAULT 0, open INTEGER DEFAULT 0, mid TEXT, UNIQUE(dev, mid));
      CREATE INDEX IF NOT EXISTS reply_ask ON reply(ask, id);
      CREATE TABLE IF NOT EXISTS speek(id INTEGER, dev TEXT, PRIMARY KEY(id, dev));
      CREATE TABLE IF NOT EXISTS sflag(kind TEXT, id INTEGER, dev TEXT, why TEXT, PRIMARY KEY(kind, id, dev));
      CREATE TABLE IF NOT EXISTS host(h TEXT PRIMARY KEY, n INTEGER, first INTEGER, last INTEGER);
    `);
    ctx.setWebSocketAutoResponse(new WebSocketRequestResponsePair('?', '!'));
  }
  one(q, ...a) { return this.sql.exec(q, ...a).toArray()[0] }
  conf(k, v) { if (v === undefined) return this.one('SELECT v FROM conf WHERE k=?', k)?.v; this.sql.exec('INSERT INTO conf VALUES(?,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v', k, String(v)) }
  // 同一把鑰匙在 ms 毫秒內最多 max 次
  over(key, max, ms) {
    const now = Date.now(); if (this.hit.size > 5000) for (const [k, L] of this.hit) if (now - L.at(-1) > 864e5 || this.hit.size > 9000) this.hit.delete(k);
    const L = (this.hit.get(key) || []).filter(t => now - t < ms); if (L.length >= max) { this.hit.set(key, L); return true } L.push(now); this.hit.set(key, L); return false;
  }
  async fetch(req) {
    const u = new URL(req.url);
    if (u.pathname === '/copy') return json({ at: Date.now(), posts: this.page() });
    const ip = (await sha('萬春' + new Date().toISOString().slice(0, 10) + (req.headers.get('cf-connecting-ip') || ''))).slice(0, 16);
    if (u.pathname === '/desk/do') return this.desk(req, ip);
    if (req.headers.get('upgrade') !== 'websocket') return new Response('要用連線的', { status: 426 });
    if (this.over('ws' + ip, 240, 6e5)) return new Response('太多次了', { status: 429 });
    const [a, b] = Object.values(new WebSocketPair());
    this.ctx.acceptWebSocket(b);
    b.serializeAttachment({ ip, host: hostOf(req.headers.get('origin')), t: Date.now() });
    return new Response(null, { status: 101, webSocket: a });
  }
  // 還活著的連線（手機鎖螢幕、網路斷掉的不算）
  live() {
    const now = Date.now();
    return this.ctx.getWebSockets().filter(w => { const a = w.deserializeAttachment(); if (!a?.id) return false; const p = this.ctx.getWebSocketAutoResponseTimestamp(w); return now - Math.max(a.t, a.seen || 0, p ? +p : 0) < 1e5 });
  }
  seats() {
    if (this.timer) return;
    this.timer = setTimeout(() => {
      this.timer = 0;
      const L = this.live(), n = new Set(L.map(w => w.deserializeAttachment().who)).size, all = this.total();
      for (const w of L) this.to(w, { t: 'seats', n: Math.max(0, n - 1), all });
    }, 700);
  }
  total() { return this.one('SELECT COUNT(*) c FROM seat').c }
  to(w, o) { try { w.send(JSON.stringify(o)) } catch { } }
  room(o, but) { for (const w of this.live()) if (w !== but && w.deserializeAttachment().talk) this.to(w, typeof o === 'function' ? o(w.deserializeAttachment()) : o) }
  view(r, me) { return { id: r.id, text: r.text, pic: r.pic || 0, art: r.art || '', at: r.t, name: r.boss ? '巧克力' : r.name || '', tag: r.tag, boss: r.boss ? 1 : 0, mine: me && r.dev === me ? 1 : 0, ...(r.hide ? { hide: 1 } : {}) } }
  page(before, me, boss) {
    return this.sql.exec(`SELECT p.*, d.name, d.tag, d.boss FROM post p JOIN dev d ON d.id=p.dev WHERE p.id < ? ${boss ? '' : 'AND p.hide=0'} ORDER BY p.id DESC LIMIT ${PAGE}`, before || 1e15).toArray().map(r => this.view(r, me));
  }
  me(d) { const s = this.one('SELECT * FROM seat WHERE no=?', d.no); return { no: d.no, stub: s ? s.stub : '', name: d.boss ? '巧克力' : d.name, tag: d.tag, boss: d.boss } }
  newSeat() {
    // 先補退掉的空號，沒有空號才往後加
    const gap = this.one('SELECT (CASE WHEN NOT EXISTS(SELECT 1 FROM seat WHERE no=1) THEN 1 ELSE (SELECT MIN(a.no)+1 FROM seat a LEFT JOIN seat b ON b.no=a.no+1 WHERE b.no IS NULL) END) n').n;
    this.sql.exec('INSERT INTO seat VALUES(?,?,?)', gap, rand(4), Date.now()); return gap;
  }
  async webSocketMessage(w, raw) {
    if (typeof raw !== 'string' || raw.length > (raw.startsWith('{"t":"gsave"') ? 60000 : 6000)) return w.close(1009, 'big');
    let m; try { m = JSON.parse(raw) } catch { return }
    const a = w.deserializeAttachment() || {}; a.seen = Date.now();
    if (m.t === 'in') return this.enter(w, a, m);
    if (!a.id) return;
    w.serializeAttachment(a);
    if (a.guest) return m.t === 'talk' ? this.talk(w, a, { id: '' }, m) : m.t === 'more' ? this.more(w, a, {}, m) : 0;
    const d = this.one('SELECT * FROM dev WHERE id=?', a.id); if (!d) return this.to(w, { t: 'again' });
    const f = { talk: this.talk, say: this.say, w: this.typing, more: this.more, flag: this.flag, del: this.del, name: this.rename, stub: this.stub, score: this.score, rank: this.rank, review: this.review, gsave: this.gsave, glist: this.glist, gread: this.gread, gmine: this.gmine, gthank: this.gthank, gflag: this.gflag, at: this.at, sos: this.sos, ask: this.ask, reply: this.reply, sopen: this.sopen, sflag: this.sflag, sdel: this.sdel, sdone: this.sdone }[m.t];
    if (f) await f.call(this, w, a, d, m);
  }
  async enter(w, a, m) {
    if (!this.conf('key')) return this.to(w, { t: 'shut' });
    if (m.guest) { a.id = a.who = 'guest' + rand(12); a.guest = 1; w.serializeAttachment(a); this.to(w, { t: 'in', me: null }); return this.seats() }
    if (typeof m.id !== 'string' || !/^[0-9a-f]{32}$/.test(m.id)) return w.close(1008, 'id');
        const id = await sha('dev' + m.id), now = Date.now(), host = a.host || String(m.host || '').replace(/[^\w.-]/g, '').slice(0, 80) || '（沒有網址）';
    let d = this.one('SELECT * FROM dev WHERE id=?', id);
    if (!d) {
      if (this.over('new' + a.ip, 120, 36e5)) return this.to(w, { t: 'busy' });
      let tag = rand(5); while (this.one('SELECT 1 FROM dev WHERE tag=?', tag)) tag = rand(5);
      this.sql.exec('INSERT INTO dev(id,no,tag,host,t) VALUES(?,?,?,?,?)', id, this.newSeat(), tag, host, now);
      this.sql.exec('INSERT INTO host VALUES(?,1,?,?) ON CONFLICT(h) DO UPDATE SET n=n+1,last=excluded.last', host, now, now);
      d = this.one('SELECT * FROM dev WHERE id=?', id);
    } else this.sql.exec('INSERT INTO host VALUES(?,1,?,?) ON CONFLICT(h) DO UPDATE SET last=excluded.last', host, now, now);
    a.id = id; a.who = d.no || id; a.at = this.reach(d, m.at); w.serializeAttachment(a);
    this.to(w, { t: 'in', me: this.me(d), mail: this.mail(id) }); this.seats();
  }
  talk(w, a, d, m) {
    a.talk = m.on ? 1 : 0; w.serializeAttachment(a);
    if (a.talk) this.to(w, { t: 'page', posts: this.page(0, d.id, d.boss), now: Date.now(), first: 1 });
  }
  more(w, a, d, m) { if (!this.over('m' + a.id, 30, 6e4)) this.to(w, { t: 'page', posts: this.page(+m.before || 0, d.id, d.boss) }) }
  typing(w, a, d, m) { if (!a.talk || this.over('w' + a.id, 40, 6e4)) return; this.room({ t: 'w', name: d.boss ? '巧克力' : d.name, tag: d.boss ? '' : d.tag, on: m.on ? 1 : 0 }, w) }
  say(w, a, d, m) {
    const no = why => this.to(w, { t: 'no', mid: m.mid, why }), mid = String(m.mid || '').slice(0, 24);
    const text = String(m.text || '').replace(/[\u0000-\u0009\u000b-\u001f\u200b-\u200f\u2028-\u202e\u2060-\u206f\ufeff]/g, '').replace(/\n{3,}/g, '\n\n').trim(), pic = Number.isInteger(m.pic) && m.pic > 0 && m.pic < 11 ? m.pic : 0;
    const art = artOf(m.art, 25); if (art === null) return no('art');
    if (!mid || !text && !pic && !art) return no('empty');
    if ([...text].length > 200) return no('long');
    const same = this.one('SELECT id FROM post WHERE dev=? AND mid=?', d.id, mid); if (same) return this.to(w, { t: 'ok', mid, id: same.id });
    if (d.mute) return no('mute');
    const bad = d.boss ? '' : check(text); if (bad) return no(bad);
    if (!d.boss) {
      if (text && this.one('SELECT 1 FROM post WHERE dev=? AND text=? AND pic=? AND t>?', d.id, text, pic, Date.now() - 12e4)) return no('same');
      if (this.over('sd' + d.id, 300, 864e5) || this.over('si' + a.ip, 60, 6e4)) return no('many');
      if (this.over('s' + d.id, 5, 12e3)) return no('fast');
    }
    this.sql.exec('INSERT INTO post(dev,text,pic,t,mid,art) VALUES(?,?,?,?,?,?)', d.id, text, pic, Date.now(), mid, art);
    const r = this.one('SELECT p.*,d.name,d.tag,d.boss FROM post p JOIN dev d ON d.id=p.dev WHERE p.dev=? AND p.mid=?', d.id, mid);
    this.sql.exec('DELETE FROM post WHERE id <= (SELECT id FROM post ORDER BY id DESC LIMIT 1 OFFSET ?)', KEEP * 25);
    this.to(w, { t: 'ok', mid, id: r.id });
    this.room(x => ({ t: 'post', post: this.view(r, x.id) }));
  }
  gone(id) { this.room({ t: 'gone', id }) }
  flag(w, a, d, m) {
    const p = this.one('SELECT * FROM post WHERE id=?', +m.id || 0); if (!p || p.dev === d.id || this.over('f' + d.id, 20, 36e5)) return this.to(w, { t: 'flagged', id: m.id });
    this.sql.exec('INSERT OR IGNORE INTO flag VALUES(?,?)', p.id, d.id);
    const n = this.one('SELECT COUNT(*) c FROM flag WHERE post=?', p.id).c, boss = this.one('SELECT boss FROM dev WHERE id=?', p.dev)?.boss;
    if (n >= HIDE && !boss && !p.hide) { this.sql.exec('UPDATE post SET hide=1 WHERE id=?', p.id); this.gone(p.id) }
    this.to(w, { t: 'flagged', id: p.id });
  }
  del(w, a, d, m) {
    const p = this.one('SELECT * FROM post WHERE id=?', +m.id || 0); if (!p || !d.boss && p.dev !== d.id) return;
    this.sql.exec('DELETE FROM post WHERE id=?', p.id); this.sql.exec('DELETE FROM flag WHERE post=?', p.id); this.gone(p.id);
  }
  async rename(w, a, d, m) {
    if (m.key !== undefined) {
      if (this.over('k' + a.ip, 6, 36e5) || this.over('k', 60, 36e5)) return this.to(w, { t: 'name', why: 'tries' });
      if (!await this.isKey(String(m.key))) return this.to(w, { t: 'name', why: 'key' });
      this.sql.exec('UPDATE dev SET boss=1 WHERE id=?', d.id);
    } else {
      if (this.over('nt' + d.id, 60, 36e5)) return this.to(w, { t: 'name', why: 'tries' });
      const r = okName(m.name); if (!r.ok) return this.to(w, { t: 'name', why: r.why });
      if (r.norm && this.one('SELECT 1 FROM dev WHERE norm=? AND id<>?', r.norm, d.id)) return this.to(w, { t: 'name', why: 'taken' });
      if (r.name !== d.name && this.over('n' + d.id, 10, 36e5)) return this.to(w, { t: 'name', why: 'tries' });
      this.sql.exec('UPDATE dev SET name=?,norm=?,boss=0 WHERE id=?', r.name, r.norm || '', d.id);
    }
    const x = this.me(this.one('SELECT * FROM dev WHERE id=?', d.id));
    this.to(w, { t: 'name', me: x }); this.room({ t: 'named', tag: d.tag, name: x.name, boss: x.boss ? 1 : 0 });
  }
  // ── 排行榜：每人每種玩法留最好的一筆 ──
  score(w, a, d, m) {
    const mode = m.mode === 'guide' ? 'guide' : 'deduce', sc = Math.round(+m.score), secs = Number.isInteger(m.secs) && m.secs > 0 && m.secs < 4e6 ? m.secs : null, run = String(m.run || '').slice(0, 16);
    if (!(sc >= 0 && sc <= 100) || this.over('sc' + d.id, 30, 36e5)) return;
    const old = this.one('SELECT * FROM score WHERE dev=? AND mode=?', d.id, mode);
    if (old && old.run !== run && (old.score > sc || old.score === sc && (old.secs ?? 1e9) <= (secs ?? 1e9))) return;
    if (old && old.run === run && old.score === sc && old.secs === secs) return;
    this.sql.exec('INSERT INTO score VALUES(?,?,?,?,?,?) ON CONFLICT(dev,mode) DO UPDATE SET run=excluded.run,score=excluded.score,secs=excluded.secs,t=excluded.t', d.id, mode, run, sc, secs, Date.now());
    this.pushRank(mode);
  }
  top(mode, me) {
    const L = this.sql.exec('SELECT s.score,s.secs,s.dev,d.name,d.tag,d.boss FROM score s JOIN dev d ON d.id=s.dev WHERE s.mode=? ORDER BY s.score DESC, COALESCE(s.secs,999999999), s.t LIMIT 50', mode).toArray();
    const mine = me && this.one('SELECT * FROM score WHERE dev=? AND mode=?', me, mode);
    const at = mine ? this.one('SELECT COUNT(*) c FROM score WHERE mode=? AND (score>? OR score=? AND (COALESCE(secs,999999999)<COALESCE(?,999999999) OR COALESCE(secs,999999999)=COALESCE(?,999999999) AND t<?))', mode, mine.score, mine.score, mine.secs, mine.secs, mine.t).c + 1 : 0;
    return { t: 'rank', mode, all: this.one('SELECT COUNT(*) c FROM score WHERE mode=?', mode).c, at, list: L.map(x => ({ score: x.score, secs: x.secs, name: x.boss ? '巧克力' : x.name, tag: x.tag, boss: x.boss ? 1 : 0, mine: x.dev === me ? 1 : 0 })), me: mine ? { score: mine.score, secs: mine.secs } : null };
  }
  rank(w, a, d, m) { a.rank = m.off ? '' : m.mode === 'guide' ? 'guide' : 'deduce'; w.serializeAttachment(a); if (a.rank) this.to(w, this.top(a.rank, d.id)) }
  pushRank(mode) {
    if (this.rt?.[mode]) return; this.rt ??= {};
    this.rt[mode] = setTimeout(() => { this.rt[mode] = 0; for (const w of this.live()) { const a = w.deserializeAttachment(); if (a.rank === mode) this.to(w, this.top(mode, a.id)) } }, 900);
  }
  // ── 意見單：只有巧克力看得到，打幾顆星都收 ──
  review(w, a, d, m) {
    if (this.over('rv' + d.id, 20, 36e5)) return;
    const stars = Math.min(5, Math.max(0, Math.round((+m.stars || 0) * 2) / 2)), words = String(m.words || '').slice(0, 400), pic = Number.isInteger(m.pic) && m.pic > 0 && m.pic < 11 ? m.pic : 0;
    if (!stars && !words.trim() && !pic) return;
    this.sql.exec('INSERT INTO review VALUES(?,?,?,?,?,?) ON CONFLICT(dev) DO UPDATE SET stars=excluded.stars,words=excluded.words,pic=excluded.pic,mode=excluded.mode,t=excluded.t', d.id, stars, words, pic, m.mode === 'guide' ? 'guide' : 'deduce', Date.now());
    this.to(w, { t: 'reviewed' });
  }
  // ── 玩家攻略：看完的人寫，一人一份；別人只拿得到他玩到的那一場為止 ──
  gsave(w, a, d, m) {
    const bad = {}, cells = {}, arts = {}; if (d.mute) return this.to(w, { t: 'gsaved', why: 'mute' }); if (this.over('gs' + d.id, 40, 36e5)) return this.to(w, { t: 'gsaved', why: 'tries' });
    for (let n = 1; n <= 24; n++) { const x = String(m.cells?.[n] || '').replace(/[\u0000-\u0009\u000b-\u001f\u200b-\u200f\u2028-\u202e\u2060-\u206f\ufeff]/g, '').trim(); if (!x) continue; const why = [...x].length > 300 ? 'long' : d.boss ? '' : check(x) || (spoil(x, n) ? 'boom' : ''); if (why) bad[n] = why; else cells[n] = x }
    for (let n = 1; n <= 24; n++) { const x = artOf(m.arts?.[n], n); if (x === null) bad[n] = bad[n] || 'art'; else if (x) { arts[n] = x; cells[n] ??= '' } }
    if (Object.keys(bad).length) return this.to(w, { t: 'gsaved', bad });
    const n = Object.keys(cells).length, old = this.one('SELECT * FROM guide WHERE dev=?', d.id);
    if (!n) { if (old) { this.sql.exec('DELETE FROM thanks WHERE guide=?', old.id); this.sql.exec('DELETE FROM gflag WHERE guide=?', old.id); this.sql.exec('DELETE FROM guide WHERE id=?', old.id) } return this.to(w, { t: 'gsaved', n: 0 }) }
    this.sql.exec('INSERT INTO guide(dev,cells,n,t,arts) VALUES(?,?,?,?,?) ON CONFLICT(dev) DO UPDATE SET cells=excluded.cells,n=excluded.n,t=excluded.t,arts=excluded.arts', d.id, JSON.stringify(cells), n, Date.now(), JSON.stringify(arts));
    this.to(w, { t: 'gsaved', n });
  }
  gmine(w, a, d) { const g = this.one('SELECT * FROM guide WHERE dev=?', d.id); this.to(w, { t: 'gmine', cells: g ? JSON.parse(g.cells) : {}, arts: g ? JSON.parse(g.arts) : {}, helped: g ? g.helped : 0, hide: g?.hide ? 1 : 0 }) }
  glist(w, a, d, m) {
    if (this.over('gl' + d.id, 60, 6e4)) return; const n = Math.min(24, Math.max(1, +m.n | 0));
    const L = this.sql.exec('SELECT g.id,g.n,g.helped,g.t,g.dev,g.cells,d.name,d.tag,d.boss FROM guide g JOIN dev d ON d.id=g.dev WHERE g.hide=0 ORDER BY g.helped DESC, g.n DESC, g.t DESC LIMIT 200').toArray();
    const has = x => x.cells.includes('"' + n + '":') ? 1 : 0;
    this.to(w, { t: 'glist', n, list: L.sort((x, y) => has(y) - has(x)).slice(0, 40).map(x => ({ id: x.id, n: Object.keys(JSON.parse(x.cells)).filter(k => +k <= Math.min(n, (d.at || 0) + 1)).length, helped: x.helped, has: has(x), name: x.boss ? '巧克力' : x.name, tag: x.tag, boss: x.boss ? 1 : 0, mine: x.dev === d.id ? 1 : 0 })).filter(x => x.n) });
  }
  gread(w, a, d, m) {
    if (this.over('gr' + d.id, 60, 6e4)) return; const n = Math.min(24, Math.max(1, Math.min(+m.n | 0, (d.at || 0) + 1))), g = this.one('SELECT g.*,d.name,d.tag,d.boss FROM guide g JOIN dev d ON d.id=g.dev WHERE g.id=? AND g.hide=0', +m.id || 0); if (!g) return this.to(w, { t: 'gread', id: m.id, gone: 1 });
    const all = JSON.parse(g.cells), pics = JSON.parse(g.arts), cells = {}, arts = {}; for (const k in all) if (+k <= n) { cells[k] = all[k]; if (pics[k]) arts[k] = pics[k] }
    this.to(w, { t: 'gread', id: g.id, n, cells, arts, name: g.boss ? '巧克力' : g.name, tag: g.tag, boss: g.boss ? 1 : 0, mine: g.dev === d.id ? 1 : 0, helped: g.helped, did: this.one('SELECT 1 x FROM thanks WHERE guide=? AND dev=?', g.id, d.id) ? 1 : 0, told: this.one('SELECT 1 x FROM gflag WHERE guide=? AND dev=?', g.id, d.id) ? 1 : 0 });
  }
  gthank(w, a, d, m) {
    const g = this.one('SELECT * FROM guide WHERE id=?', +m.id || 0); if (!g || g.dev === d.id || this.over('gt' + a.ip, 60, 36e5)) return;
    this.sql.exec('INSERT OR IGNORE INTO thanks VALUES(?,?)', g.id, d.id); this.sql.exec('UPDATE guide SET helped=(SELECT COUNT(*) FROM thanks WHERE guide=?) WHERE id=?', g.id, g.id); this.to(w, { t: 'gthanked', id: g.id });
  }
  gflag(w, a, d, m) {
    const g = this.one('SELECT * FROM guide WHERE id=?', +m.id || 0); if (!g || g.dev === d.id || this.over('f' + d.id, 20, 36e5)) return this.to(w, { t: 'gflagged', id: m.id });
    this.sql.exec('INSERT OR IGNORE INTO gflag VALUES(?,?)', g.id, d.id); if (this.one('SELECT COUNT(*) c FROM gflag WHERE guide=?', g.id).c >= HIDE) this.sql.exec('UPDATE guide SET hide=1 WHERE id=? AND dev NOT IN (SELECT id FROM dev WHERE boss=1)', g.id);
    this.to(w, { t: 'gflagged', id: g.id });
  }
  // ── 卡關求救：在第 n 場問，只有過了第 n 場的人拿得到；誰過到哪裡記在這邊，不靠畫面藏 ──
  reach(d, n) {
    n = Math.min(25, Math.max(0, +n | 0)); if (n <= (d.at || 0)) return d.at || 0;
    this.sql.exec('UPDATE dev SET at=? WHERE id=?', n, d.id); d.at = n;
    const L = this.sql.exec('SELECT id FROM ask WHERE dev=? AND n<=? AND done=0', d.id, n).toArray(); // 自己過了這一場，那幾題就算解開
    for (const k of L) { this.sql.exec('UPDATE ask SET done=1 WHERE id=?', k.id); this.stir(k.id) }
    return n;
  }
  at(w, a, d, m) { a.at = this.reach(d, m.n); w.serializeAttachment(a); if (a.sos) this.sos(w, a, d, { on: 1 }) }
  mail(id) { return this.one('SELECT COUNT(*) c FROM reply r JOIN ask k ON k.id=r.ask WHERE k.dev=? AND r.dev<>? AND r.hide=0 AND r.id>k.seen AND k.hide=0', id, id).c }
  // 沒看完的人看得到這裡，所以沒取名字的一律叫劇院友友；名字本身會爆雷的也是
  sname(r) { return { name: r.boss ? '巧克力' : r.name && !spoil(r.name) ? r.name : '', tag: r.tag, boss: r.boss ? 1 : 0 } }
  // 回覆對每個還沒看完的人都先蓋著（問的人追問的那句不用），自己按了才打開
  rview(r, me, asker, ended, from) {
    const mine = r.dev === me ? 1 : 0, cover = !mine && !ended && r.dev !== from && !this.one('SELECT 1 FROM speek WHERE id=? AND dev=?', r.id, me) ? 1 : 0;
    return { id: r.id, ask: r.ask, at: r.t, ...this.sname(r), mine, ...(cover ? { cover: 1, pic: r.art ? 1 : 0 } : { text: r.text, art: r.art || '' }), told: this.one("SELECT why FROM sflag WHERE kind='r' AND id=? AND dev=?", r.id, me)?.why || '' };
  }
  aview(k, me, at) {
    const mine = k.dev === me ? 1 : 0, L = this.sql.exec('SELECT r.*,d.name,d.tag,d.boss FROM reply r JOIN dev d ON d.id=r.dev WHERE r.ask=? AND r.hide=0 ORDER BY r.id LIMIT 30', k.id).toArray().filter(r => at >= 25 || r.dev === me || !this.one("SELECT 1 FROM sflag WHERE kind='r' AND id=?", r.id)).map(r => this.rview(r, me, mine, at >= 25, k.dev)); // 有人說爆雷或檢舉，還沒看完的人就先看不到，等巧克力看
    return { id: k.id, n: k.n, text: k.text, art: k.art || '', at: k.t, done: k.done, ...this.sname(k), mine, re: L, told: mine ? '' : this.one("SELECT why FROM sflag WHERE kind='a' AND id=? AND dev=?", k.id, me)?.why || '' };
  }
  sos(w, a, d, m) {
    a.sos = m.on ? 1 : 0; w.serializeAttachment(a); if (!a.sos || this.over('so' + d.id, 60, 6e4)) return;
    const Q = 'SELECT k.*,d.name,d.tag,d.boss FROM ask k JOIN dev d ON d.id=k.dev WHERE ', mine = this.sql.exec(Q + 'k.dev=? AND k.hide=0 ORDER BY k.id DESC LIMIT 20', d.id).toArray();
    const L = this.sql.exec(Q + 'k.dev<>? AND k.hide=0 AND k.n<=? ORDER BY k.done, EXISTS(SELECT 1 FROM reply r WHERE r.ask=k.id AND r.hide=0), k.id DESC LIMIT 30', d.id, d.boss ? 25 : d.at || 0).toArray();
    this.to(w, { t: 'sos', at: d.at || 0, mine: mine.map(k => this.aview(k, d.id, d.at)), list: L.map(k => this.aview(k, d.id, d.at)) });
    this.sql.exec('UPDATE ask SET seen=COALESCE((SELECT MAX(id) FROM reply),0) WHERE dev=?', d.id);
  }
  // 這一題的樣子變了：問的人、還有正在看而且過了那一場的人，各自拿自己該看到的版本
  stir(id, fresh) {
    const k = this.one('SELECT k.*,d.name,d.tag,d.boss FROM ask k JOIN dev d ON d.id=k.dev WHERE k.id=?', id);
    for (const w of this.live()) {
      const a = w.deserializeAttachment(), own = k && a.id === k.dev; if (a.guest || !k && !a.sos) continue;
      if (!k || k.hide) { if (a.sos) this.to(w, { t: 'sgone', id }); continue }
      if (own && fresh && a.id !== fresh) this.to(w, { t: 'smail', n: k.n, mail: a.sos ? 0 : this.mail(a.id) });
      if (a.sos && (own || (a.at || 0) >= k.n || this.one('SELECT boss FROM dev WHERE id=?', a.id)?.boss)) { this.to(w, { t: 'sone', ask: this.aview(k, a.id, a.at || 0) }); if (own) this.sql.exec('UPDATE ask SET seen=COALESCE((SELECT MAX(id) FROM reply),0) WHERE id=?', k.id) }
    }
  }
  ask(w, a, d, m) {
    const mid = String(m.mid || '').slice(0, 24), no = why => this.to(w, { t: 'sno', mid, why }), n = +m.n | 0, text = tidy(m.text), art = artOf(m.art, n);
    if (n < 1 || n > 24 || n > (d.at || 0) + 1) return no('early'); if (art === null) return no('art'); if (!mid || !text && !art) return no('empty'); if ([...text].length > 200) return no('long');
    if (this.one('SELECT 1 FROM ask WHERE dev=? AND mid=?', d.id, mid)) return this.to(w, { t: 'sok', mid }); if (d.mute) return no('mute');
    const bad = d.boss ? '' : check(text); if (bad) return no(bad);
    if (this.one('SELECT COUNT(*) c FROM ask WHERE dev=? AND n=? AND done=0', d.id, n).c >= 3) return no('three');
    if (!d.boss && (this.over('a' + d.id, 15, 864e5) || this.over('ai' + a.ip, 60, 36e5))) return no('many');
    this.sql.exec('INSERT INTO ask(dev,n,text,art,t,mid) VALUES(?,?,?,?,?,?)', d.id, n, text, art, Date.now(), mid); this.to(w, { t: 'sok', mid });
    this.stir(this.one('SELECT id FROM ask WHERE dev=? AND mid=?', d.id, mid).id);
  }
  reply(w, a, d, m) {
    const mid = String(m.mid || '').slice(0, 24), no = (why, n) => this.to(w, { t: 'sno', mid, why, n }), k = this.one('SELECT * FROM ask WHERE id=? AND hide=0', +m.ask || 0); if (!k) return no('gone');
    const own = k.dev === d.id; if (!own && !d.boss && (d.at || 0) < k.n) return no('early');
    const text = tidy(m.text), art = artOf(m.art, k.n); if (art === null) return no('later', k.n); if (!mid || !text && !art) return no('empty'); if ([...text].length > 200) return no('long');
    if (this.one('SELECT 1 FROM reply WHERE dev=? AND mid=?', d.id, mid)) return this.to(w, { t: 'sok', mid }); if (d.mute) return no('mute');
    const bad = d.boss ? '' : check(text); if (bad) return no(bad); if (!own && !d.boss && foreign(text)) return no('zh'); if (!own && spoil(text, k.n)) return no('spoil', k.n);
    if (!d.boss && (this.over('r' + d.id, 6, 3e4) || this.over('rd' + d.id, 200, 864e5) || this.over('ri' + a.ip, 60, 6e5))) return no('many');
    this.sql.exec('INSERT INTO reply(ask,dev,text,art,t,mid) VALUES(?,?,?,?,?,?)', k.id, d.id, text, art, Date.now(), mid); this.to(w, { t: 'sok', mid }); this.stir(k.id, d.id);
  }
  sopen(w, a, d, m) { const r = this.one('SELECT r.id,r.ask,k.dev,k.n FROM reply r JOIN ask k ON k.id=r.ask WHERE r.id=?', +m.id || 0); if (!r || r.dev !== d.id && (d.at || 0) < r.n) return; this.sql.exec('INSERT OR IGNORE INTO speek VALUES(?,?)', r.id, d.id); this.stir(r.ask) }
  // 檢舉和「這則爆雷了」：問的人說爆雷，他那邊馬上收掉；三個人說就大家都看不到，等巧克力看
  sflag(w, a, d, m) {
    const kind = m.kind === 'a' ? 'a' : 'r', T = kind === 'a' ? 'ask' : 'reply', x = this.one('SELECT * FROM ' + T + ' WHERE id=?', +m.id || 0); if (!x || x.dev === d.id || this.over('f' + d.id, 20, 36e5)) return;
    const k = kind === 'a' ? x : this.one('SELECT * FROM ask WHERE id=?', x.ask); if (!k || k.dev !== d.id && !d.boss && (d.at || 0) < k.n) return;
    this.sql.exec('INSERT OR REPLACE INTO sflag VALUES(?,?,?,?)', kind, x.id, d.id, m.boom ? 'boom' : 'bad');
    if (this.one('SELECT COUNT(*) c FROM sflag WHERE kind=? AND id=?', kind, x.id).c >= HIDE && !this.one('SELECT boss FROM dev WHERE id=?', x.dev)?.boss) this.sql.exec('UPDATE ' + T + ' SET hide=1 WHERE id=?', x.id);
    this.stir(k.id);
  }
  drop(kind, id) {
    if (kind === 'r') { const r = this.one('SELECT ask FROM reply WHERE id=?', id); this.sql.exec('DELETE FROM reply WHERE id=?', id); this.sql.exec("DELETE FROM sflag WHERE kind='r' AND id=?", id); if (r) this.stir(r.ask); return }
    this.sql.exec("DELETE FROM sflag WHERE kind='r' AND id IN (SELECT id FROM reply WHERE ask=?)", id); this.sql.exec('DELETE FROM reply WHERE ask=?', id); this.sql.exec('DELETE FROM ask WHERE id=?', id); this.sql.exec("DELETE FROM sflag WHERE kind='a' AND id=?", id); this.stir(id);
  }
  sdel(w, a, d, m) { const x = this.one('SELECT dev FROM ' + (m.kind === 'a' ? 'ask' : 'reply') + ' WHERE id=?', +m.id || 0); if (x && (d.boss || x.dev === d.id)) this.drop(m.kind === 'a' ? 'a' : 'r', +m.id) }
  sdone(w, a, d, m) { this.sql.exec('UPDATE ask SET done=? WHERE id=? AND dev=?', m.on ? 1 : 0, +m.id || 0, d.id); this.stir(+m.id || 0) }
  // 舊票根只認「第幾位」，不帶名字、留言、存檔過來
  stub(w, a, d, m) {
    const x = String(m.stub || '').normalize('NFKC').toUpperCase().match(/^\D{0,4}(\d{1,7})\D{0,3}([0-9A-Z]{4})$/), no = why => this.to(w, { t: 'stub', why });
    if (this.over('t' + a.ip, 8, 36e5) || this.over('t' + d.id, 8, 36e5)) return no('tries');
    if (!x) return no('shape');
    if (this.over('tn' + +x[1], 20, 864e5)) return no('tries');
    const s = this.one('SELECT * FROM seat WHERE no=? AND stub=?', +x[1], x[2]); if (!s) return no('none');
    const old = d.no;
    if (old !== s.no) {
      this.sql.exec('UPDATE dev SET no=? WHERE id=?', s.no, d.id);
      if (!this.one('SELECT 1 FROM dev WHERE no=?', old)) this.sql.exec('DELETE FROM seat WHERE no=?', old);
      for (const y of this.ctx.getWebSockets()) { const b = y.deserializeAttachment(); if (b?.id === d.id) { b.who = s.no; y.serializeAttachment(b) } }
    }
    this.to(w, { t: 'stub', me: this.me(this.one('SELECT * FROM dev WHERE id=?', d.id)) }); this.seats();
  }
  webSocketClose(w, code) { const a = w.deserializeAttachment(); if (a) { a.id = ''; try { w.serializeAttachment(a) } catch { } } try { w.close(code === 1005 || code === 1006 ? 1000 : code) } catch { } this.seats() }
  webSocketError(w) { this.webSocketClose(w, 1000) }

  // ── 巧克力的櫃台 ──
  async isKey(k) { const salt = this.conf('salt'), v = this.conf('key'); return !!v && await slow(k, salt) === v }
  async desk(req, ip) {
    if (req.method !== 'POST') return json({ why: 'post' });
    let m; try { m = await req.json() } catch { return json({ why: 'bad' }) }
    if (m.do === 'state') return json({ set: !!this.conf('key') });
    const key = String(m.key || '');
    if (m.do === 'set') {
      if (this.conf('key')) return json({ why: 'have' });
      if ([...key].length < 8) return json({ why: 'short' });
      const salt = rand(16), v = await slow(key, salt); if (this.conf('key')) return json({ why: 'have' });
      this.conf('salt', salt); this.conf('key', v); return json({ ok: 1 });
    }
    if (this.over('k' + ip, 60, 36e5)) return json({ why: 'tries' });
    if (!await this.isKey(key)) { if (this.over('kb' + ip, 8, 36e5)) return json({ why: 'tries' }); return json({ why: 'key' }) }
    if (m.do === 'keep') { this.sql.exec('UPDATE post SET hide=0 WHERE id=?', +m.id); this.sql.exec('DELETE FROM flag WHERE post=?', +m.id) }
    if (m.do === 'del') { this.sql.exec('DELETE FROM post WHERE id=?', +m.id); this.sql.exec('DELETE FROM flag WHERE post=?', +m.id); this.gone(+m.id) }
    if (m.do === 'gdel') { for (const t of ['thanks', 'gflag']) this.sql.exec('DELETE FROM ' + t + ' WHERE guide=?', +m.id); this.sql.exec('DELETE FROM guide WHERE id=?', +m.id) }
    if (m.do === 'gkeep') { this.sql.exec('UPDATE guide SET hide=0 WHERE id=?', +m.id); this.sql.exec('DELETE FROM gflag WHERE guide=?', +m.id) }
    if (m.do === 'xdel') { const [k, i] = String(m.id).split('/'); this.drop(k, +i) }
    if (m.do === 'xkeep') { const [k, i] = String(m.id).split('/'), T = k === 'a' ? 'ask' : 'reply'; this.sql.exec('UPDATE ' + T + ' SET hide=0 WHERE id=?', +i); this.sql.exec('DELETE FROM sflag WHERE kind=? AND id=?', k, +i); const r = k === 'a' ? { ask: +i } : this.one('SELECT ask FROM reply WHERE id=?', +i); if (r) this.stir(r.ask) }
    if (m.do === 'xmute') { const [k, i] = String(m.id).split('/'), p = this.one('SELECT dev FROM ' + (k === 'a' ? 'ask' : 'reply') + ' WHERE id=?', +i); if (p) this.sql.exec('UPDATE dev SET mute=? WHERE id=? AND boss=0', m.on ? 1 : 0, p.dev) }
    if (m.do === 'sdel') { const [tag, mode] = String(m.id).split('/'); this.sql.exec('DELETE FROM score WHERE mode=? AND dev IN (SELECT id FROM dev WHERE tag=?)', mode || '', tag); this.pushRank(mode === 'guide' ? 'guide' : 'deduce') }
    if (m.do === 'mute') { const p = this.one('SELECT dev FROM post WHERE id=?', +m.id); if (p) this.sql.exec('UPDATE dev SET mute=? WHERE id=? AND boss=0', m.on ? 1 : 0, p.dev) }
    if (m.do === 'clear' && m.sure === '清場') {
      this.sql.exec('DELETE FROM post'); this.sql.exec('DELETE FROM flag'); this.sql.exec('DELETE FROM dev'); this.sql.exec('DELETE FROM seat'); this.sql.exec('DELETE FROM host'); for (const t of ['score', 'review', 'guide', 'thanks', 'gflag', 'ask', 'reply', 'sflag', 'speek']) this.sql.exec('DELETE FROM ' + t); this.hit.clear(); this.conf('open', Date.now());
      for (const w of this.ctx.getWebSockets()) { this.to(w, { t: 'again' }); const a = w.deserializeAttachment() || {}; a.id = ''; a.talk = 0; a.rank = ''; a.sos = 0; a.at = 0; w.serializeAttachment(a) }
    }
    const L = this.live();
    return json({ ok: 1, now: new Set(L.map(w => w.deserializeAttachment().who)).size, all: this.total(), open: +this.conf('open') || 0, hosts: this.sql.exec('SELECT * FROM host ORDER BY n DESC LIMIT 30').toArray(),
      stars: this.one('SELECT COUNT(*) n, ROUND(AVG(NULLIF(stars,0)),2) avg FROM review'), reviews: this.sql.exec('SELECT r.stars,r.words,r.pic,r.mode,r.t,d.name,d.tag FROM review r JOIN dev d ON d.id=r.dev ORDER BY r.t DESC LIMIT 100').toArray(),
      scores: this.sql.exec('SELECT s.mode,s.score,s.secs,d.name,d.tag FROM score s JOIN dev d ON d.id=s.dev ORDER BY s.score DESC, s.secs LIMIT 60').toArray(),
      guides: this.sql.exec('SELECT g.id,g.n,g.helped,g.hide,g.t,g.cells,g.arts,d.name,d.tag,(SELECT COUNT(*) FROM gflag f WHERE f.guide=g.id) f FROM guide g JOIN dev d ON d.id=g.dev ORDER BY f DESC, g.t DESC LIMIT 60').toArray(),
      sos: this.sql.exec(`SELECT * FROM (SELECT 'a/'||k.id id,k.n,k.text,k.art,k.t,k.hide,k.done,d.name,d.tag,d.mute,d.boss,(SELECT COUNT(*) FROM sflag f WHERE f.kind='a' AND f.id=k.id) f,(SELECT COUNT(*) FROM sflag f WHERE f.kind='a' AND f.id=k.id AND f.why='boom') boom FROM ask k JOIN dev d ON d.id=k.dev
        UNION ALL SELECT 'r/'||r.id,k.n,r.text,r.art,r.t,r.hide,0,d.name,d.tag,d.mute,d.boss,(SELECT COUNT(*) FROM sflag f WHERE f.kind='r' AND f.id=r.id),(SELECT COUNT(*) FROM sflag f WHERE f.kind='r' AND f.id=r.id AND f.why='boom') FROM reply r JOIN ask k ON k.id=r.ask JOIN dev d ON d.id=r.dev) ORDER BY f DESC, t DESC LIMIT 80`).toArray(),
      flagged: this.sql.exec('SELECT p.id,p.text,p.pic,p.art,p.t,p.hide,d.name,d.tag,d.mute,(SELECT COUNT(*) FROM flag f WHERE f.post=p.id) n FROM post p JOIN dev d ON d.id=p.dev WHERE p.hide=1 OR EXISTS(SELECT 1 FROM flag f WHERE f.post=p.id) ORDER BY p.id DESC LIMIT 60').toArray(),
      posts: this.sql.exec('SELECT p.id,p.text,p.pic,p.art,p.t,p.hide,d.name,d.tag,d.mute,d.boss FROM post p JOIN dev d ON d.id=p.dev ORDER BY p.id DESC LIMIT 60').toArray() });
  }
}
