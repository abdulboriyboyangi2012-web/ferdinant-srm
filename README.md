# ferdinant-srm
<!DOCTYPE html>
<html lang="uz" style="color-scheme: dark;"><head><!-- frame-runtime --><script>window.__FRAME_PREAMBLE={"v":1,"cred":"cookie","capabilities":{"artifact":"artifact._omekh2P.js","assets":"assets.DblGe3uy.js","call":"call.CVoYmyGP.js","comments":"comments.tctia8wV.js","db":"db.DM2o29RC.js","desktop":"desktop.Dl1krkgH.js","dictation":"dictation.CVPpurMy.js","downloads":"downloads.B6FZP6_3.js","embed":"embed.vMwZNoAB.js","endpoints":"endpoints.BklHYiLS.js","files":"files.C9J360vx.js","mcp":"mcp.CeJDsg18.js","network":"network.B5UA9Su4.js","paste":"paste.40xLJMHt.js","permissions":"permissions.DhDaWJDj.js","reads":"reads.B0yO7GRe.js","room":"room.DIwoe5_k.js","sample":"sample.B6_RXSLN.js","self":"artifact._omekh2P.js","server":"server.Bk4UfgOa.js","tts":"tts.qQVZyRWb.js","user":"user.CZIGrvYG.js"},"transforms":"_transforms.DSWuJCOe.js","comments":"_comments.DeIpVSau.js","translate":"_translate.BqtQoBxJ.js"}                                                                                                                                                                                                                                                                                                                                       </script><script>(function(){"use strict";function ir(t){return t==="cookie"||t==="query"||t==="ticket"?t:void 0}function sr(t){return typeof t=="number"&&Number.isSafeInteger(t)&&t>0?t:void 0}var xn=3e5;function lr(t,e){try{const r=t("navigation")[0],o=[r.responseStart,r.redirectEnd-r.redirectStart,r.domContentLoadedEventStart,e(),r.connectEnd-r.domainLookupStart,r.requestStart>0?r.responseStart-r.requestStart:-1,r.decodedBodySize>0?r.responseEnd-r.responseStart:-1,r.domContentLoadedEventStart-r.responseEnd];for(let a=0;a<o.length;a++)if(o[a]>=0&&o[a]<=3e5)o[a]=o[a]|0;else{if(a<4)return;o.length=a<6?4:a}return o}catch{return}}var cr=["light","dark","system"];function ur(t){if(t===null||typeof t!="object")return!1;const e=t.__frame_init;return e!==null&&typeof e=="object"}function fr(t){return t!==null&&typeof t=="object"&&t.__frame_size_poke===!0}function dr(t){if(t===null||typeof t!="object")return!1;const e=t.__frame_host_visible;return e!==null&&typeof e=="object"&&typeof e.visible=="boolean"}function pr(t){if(t===null||typeof t!="object")return!1;const e=t.__frame_theme;if(e===null||typeof e!="object")return!1;const r=e.theme;return typeof r=="string"&&cr.includes(r)}var hr=["ok","empty","snapshot_error","snapshot_timeout","unclonable","oversize","unavailable","restore_error","withheld"],mr=["TypeError","RangeError","ReferenceError","SyntaxError","DataCloneError","QuotaExceededError","AbortError","TimeoutError","SecurityError","Error","other"];function vr(t){return typeof t=="string"&&mr.includes(t)?t:"other"}var _r=Object.freeze({until:null,now:!1}),yr="__claude_hot",gr="__claude_hot_in",wr=/^__claude_hot(?:_in)?(?::|$)/,ot=/^[0-9a-z]{1,32}$/,at=t=>t===void 0?yr:"__claude_hot:"+t,Fe=t=>t===void 0?gr:"__claude_hot_in:"+t;function Er(t,e){const r=[];for(let o=0;o<t.length;o++){const a=t.key(o);a!==null&&a!==e&&wr.test(a)&&r.push(a)}for(const o of r)t.removeItem(o)}function br(t){try{const e=JSON.parse(t)?.tab;return typeof e=="string"&&ot.test(e)?e:void 0}catch{return}}function Sr(t){let e=null;try{e=V(JSON.parse(t)?.hot)}catch{return null}return e===null||typeof e.k!="string"||!ot.test(e.k)?null:we(e.g)?{k:e.k,g:e.g}:{k:e.k}}var Kn=262144,kr=5e3,kt=/^[a-z0-9._:-]{1,64}$/,Rr=["none","hot-restart","hard-reload"],Tr=["asset","doc","added","removed"],Lr=1500,Ar=/^[0-9a-f]{64}$/;function V(t){return t!==null&&typeof t=="object"?t:null}function we(t){return typeof t=="number"&&Number.isInteger(t)&&t>=0&&t<2**31}function Rt(t){return t===void 0||typeof t=="number"&&Number.isFinite(t)}function Pr(t){return t===void 0||typeof t=="string"&&kt.test(t)}function Tt(t){const e=V(t);return e!==null&&(e.until===null||typeof e.until=="number"&&Number.isFinite(e.until))&&typeof e.now=="boolean"}function it(t){const e=V(t);return e!==null&&typeof e.ver=="string"&&e.ver.length<=128&&Rt(e.seq)&&typeof e.handoff=="string"&&hr.includes(e.handoff)&&Pr(e.note)}function Lt(t){const e=V(t);return e!==null&&we(e.gen)&&(e.phase==="final"||e.phase==="pending")&&(e.from===null||it(e.from))}function Mr(t){const e=V(t);return e!==null&&e.kv===1&&we(e.gen)&&it(e.from)&&Object.hasOwn(e,"data")}function Or(t){const e=V(t);return e!==null&&e.__frame_hot_snapshot===!0&&we(e.gen)&&typeof e.timeoutMs=="number"&&e.timeoutMs>=0&&e.timeoutMs<=6e4&&(e.handoff===void 0||typeof e.handoff=="boolean")&&(e.deadline===void 0||Tt(e.deadline))&&Rt(e.seq)&&(e.note===void 0||typeof e.note=="string")&&(e.key===void 0||typeof e.key=="string")}function Nr(t){const e=V(t);return e!==null&&e.__frame_hot_start===!0&&we(e.gen)&&it(e.from)}function Cr(t){return typeof t=="string"&&t.length>=1&&t.length<=128}function At(t){return V(t)!==null&&!Array.isArray(t)}function Ir(t){const e=V(t);return e!==null&&e.__frame_cap_grant===!0&&typeof e.cap=="string"&&Cr(e.ver)&&(e.grant===void 0||At(e.grant))&&(e.budgets===void 0||At(e.budgets)&&Object.values(e.budgets).every(Number.isFinite))&&(e.brokerGen===void 0||we(e.brokerGen))}function Fr(t){const e=V(t);return e!==null&&e.__frame_cap_rewired===!0&&(e.caps===void 0||Array.isArray(e.caps)&&e.caps.every(r=>typeof r=="string"))&&(e.brokerGen===void 0||we(e.brokerGen))}function ze(t){const e=V(t);return e!==null&&typeof e.ver=="string"&&e.ver.length<=128&&Number.isFinite(e.seq)}function Pt(t){if(t==null||typeof t=="string")return!0;const e=V(t);return e!==null&&typeof e.doc=="string"&&typeof e.profile=="string"}function Hr(t){const e=V(t);return e!==null&&typeof e.path=="string"&&Tr.includes(e.kind)&&Pt(e.from)&&Pt(e.to)}function jr(t){return t===null?null:Object.freeze(t.filter(Hr))}function Br(t){const e=V(t);return e!==null&&e.__frame_hot_update===!0&&Number.isFinite(e.id)&&ze(e.from)&&ze(e.to)&&(e.changed===null||Array.isArray(e.changed))&&Rr.includes(e.required)&&Tt(e.deadline)&&typeof e.verdictTimeoutMs=="number"&&e.verdictTimeoutMs>=0&&e.verdictTimeoutMs<=6e4&&(e.preflight===void 0||typeof e.preflight=="string"&&Ar.test(e.preflight))}function qr(t){const e=V(t);return e!==null&&e.__frame_hot_readdress===!0&&ze(e.from)&&ze(e.to)}var Re=/^[\w.-]+\.js$/;function Dr(t,e,r){return r?"inert":typeof e=="string"&&Re.test(e)?t?[e]:"inert":t?"inert":"framed"}var Mt=Object.freeze({[Symbol("claude.hot.restart")]:!0});function Ot(t,e){let r;try{r=t??sessionStorage}catch{return null}const o=at(e?.k),a=Fe(e?.k);let i=null;try{i=r.getItem(o)}catch{}try{r.removeItem(o)}catch{}try{Er(r,a)}catch{}let c=null;if(i!==null&&!(e!==null&&e.g===void 0))try{const f=JSON.parse(i);Mr(f)&&(e===null||f.gen===e.g)&&(c=f)}catch{}if(c===null)try{r.removeItem(a)}catch{}return c}function Nt(){const t=/^\/_f\/([^/]{1,128})\//.exec(location.pathname);return t?t[1]:""}var Ur=/^[^/\\?#]{1,128}$/,st=t=>Ur.test(t)&&t!=="."&&t!=="..";function Ct(t,e,r){const o=new URL(t),a="/_f/"+e+"/";if(!e||!o.pathname.startsWith(a)||!st(r))return null;const i=o.search.slice(1).split("&").filter(c=>!/^__frame_t(?:=|$)/.test(c)).join("&");return o.origin+"/_f/"+r+"/"+o.pathname.slice(a.length)+(i?"?"+i:"")+o.hash}var Ge="{}";function He(t){if(!t)return null;const e={ver:t.ver,handoff:t.handoff};return t.seq!==void 0&&(e.seq=t.seq),t.note!==void 0&&(e.note=t.note),e}function It(t,e){return t!==null&&t.note===void 0&&e?.note!==void 0?{...t,note:e.note}:t}function Ft(t){const e=t?.k;return e!==null&&typeof e=="object"?e:void 0}function Wr(t,e,r,o=null){const a=setTimeout,i=clearTimeout,c=queueMicrotask,f=performance.now.bind(performance),w=new TextEncoder;let E=null,k=null;try{E=history,k=E.replaceState.bind(E)}catch{}const _=(...n)=>{try{console.warn(...n)}catch{}};let L=Nt(),A=null;try{A=sessionStorage}catch{}const b={storage:A,fetch:typeof fetch=="function"?fetch.bind(globalThis):null,entry:location.origin+location.pathname+location.search,ver:L,priors:[],key:o?.k};let F=o?.k;const H=typeof requestAnimationFrame=="function"?requestAnimationFrame:n=>a(()=>n(f()),16);let m=e?.data??{},te=He(e?.from),D=e?.gen??0,J=e!==null,z=!1,U=!1,B=null,he=!1;const le=new AbortController;let me=null,q=null,S=null,j=!1,x=()=>{};const K=new Promise(n=>{x=n});let re=!1,be=!1,ve=!1,X,Q=null,_e=null,l=!1,h=!1,g=!1,O=!1;const W=n=>{for(const u of[at(n),Fe(n)])try{A?.removeItem(u)}catch{}},P=(n,u)=>{try{u!==null&&r.post(n,u)}catch{}},G=()=>g||=l&&(q===null||h),$=()=>{const n={__frame_hot:!0,ready:q!==null,accept:S!==null,demand:!0};O=!g,O&&(n.booting=!0),re&&(n.readData=!0),ve&&(n.threw=!0),Q?.assess&&(n.preflight=!0),P(n,B)};let Se=!1,Xe=!1,ye=!1,Ue=0,We=!1;const xe=()=>{Se||!he||ye||(Se=!0,P({__frame_reveal_hold:!0},"*"))},ne=()=>new Promise(n=>{let u,d=0;const y=N=>{if(u===void 0)u=N;else if(N!==u||++d>=8){n();return}try{H(y)}catch{n()}};try{H(y)}catch{n()}}),Ke=()=>{ye||(Ue=f()),ye=!0,P({__frame_reveal_ready:!0},"*")},Pe=n=>{Xe||(Xe=!0,n.then(u=>{if(u===!1)return;let d=null;try{d=Q?.settle?.()??null}catch{}return(d===null?ne():new Promise(y=>{a(y,50),Promise.resolve(d).then(y,y)}).then(ne)).then(Ke)}))},wt=()=>{if(We||!ye)return;We=!0;const n=()=>{try{Q?.afterReveal?.()}catch{}};n(),ne().then(()=>{n(),Ke()})},ge=(n=!1)=>{if(j||q===null||!J||!U)return;j=!0;const u=q,d=m;c(()=>{let y;try{y=u(d)}catch(C){throw x(!1),C}let N=!1;try{N=typeof y?.then=="function"}catch{}if(!N){x(!0);return}Promise.resolve(y).then(()=>x(!0),C=>{x(!1),c(()=>{throw C})})}),Pe(n?K:r.dcl.then(()=>K))},ke=n=>typeof n=="string"&&kt.test(n)?n:void 0,Me=n=>{const u={__frame_hot_restart:!0},d=ke(n?.note);d!==void 0&&(u.note=d),n?.required==="hard-reload"&&(u.required="hard-reload"),P(u,B)},Qe=Object.freeze({get data(){return U||(be=!0),!J&&!re&&(re=!0,U&&$()),m},get from(){return te},get gen(){return D},signal:le.signal,snapshot(n){typeof n=="function"&&(me=n)},ready(n){typeof n!="function"||q!==null||(q=n,xe(),$(),z&&P({__frame_hot_ready:!0,gen:D},B),ge())},accept(n){typeof n=="function"&&(S=n,$())},restart(n){const u={note:n?.note,required:n?.required};if(U){Me(u);return}const d=X;X={note:ke(d?.note)??u.note,required:d?.required==="hard-reload"||u.required==="hard-reload"?"hard-reload":void 0}}}),Ze=()=>{if(_e===null||Q===null||ie>=0&&!R)return;const[n,u]=_e;_e=null;try{Q.afterStart(n,u,ye?f()-Ue:void 0)}catch{}},ce=(n,u,d)=>{n.then(y=>{y!==!1&&(_e=[u,d],Ze())})},Oe=n=>{e!==null&&be&&(re=!0),m={},te=null,D=0;try{A?.removeItem(Fe(o?.k))}catch{}e!==null&&!n&&Pe(r.dcl.then(()=>q!==null?K:void 0))},et=()=>{Pe(r.dcl.then(()=>q!==null?K:void 0)),ce(r.dcl,Ft(e),!1)};try{addEventListener("error",()=>{ve||q!==null||(ve=!0,$())})}catch{}const tt=()=>{a(()=>{!g&&G()&&O&&$()},0)};try{l=document.readyState==="complete",l||addEventListener("load",()=>{l=!0,tt()},{once:!0})}catch{l=!0}G(),K.then(()=>{h=!0,tt()});let ie=-1,s,v,p=!0,R=!1,oe,Y=null;const se=n=>{const u=Y===null;Y=p&&n[0]!=="withheld"?n:["withheld",n[1],Ge];let d=n[0];if(p&&d!=="withheld"){const N={ver:L,handoff:d};s!==void 0&&(N.seq=s),v!==void 0&&(N.note=v);try{if(A===null)throw new Error("no storage");A.setItem(at(F),'{"kv":1,"gen":'+ie+',"from":'+JSON.stringify(N)+(oe!==void 0?',"k":'+JSON.stringify(oe):"")+',"data":'+(d==="ok"?n[2]:Ge)+"}")}catch{d="unavailable"}}else{d="withheld",W(F);try{Q?.release?.()}catch{}}const y={__frame_hot_snapshotted:!0,gen:ie,handoff:d,bytes:n[1]};n[3]!==void 0&&(y.errName=n[3]),P(y,B),u&&(d==="snapshot_error"||d==="unclonable"||d==="oversize")&&_("claude.hot: snapshot",d,n[3])},Ne=n=>{try{return vr(n?.name)}catch{return"other"}},Ce=(n,u,d=0)=>se(u===void 0?[n,d,Ge]:[n,d,Ge,Ne(u)]),In=n=>{if(n.gen<=ie)return;const u=ie>=0;if(ie=n.gen,s=n.seq,v=ke(n.note),typeof n.key=="string"&&ot.test(n.key)&&n.key!==F&&(W(F),F=n.key),p&&=n.handoff!==!1,u){Y!==null?se(Y):R&&P({__frame_hot_held:!0,gen:ie},B);return}le.abort();const d=Object.freeze({handoff:p,timeoutMs:n.timeoutMs,deadline:n.deadline??_r}),y=me,N=()=>{if(p)try{oe=Q?.capture()}catch{}if(y===null){Ce("empty");return}let M=!1;const Z=a(()=>{M||(M=!0,Ce("snapshot_timeout"))},Math.max(0,d.timeoutMs));Promise.resolve().then(()=>y(d)).then(Ie=>{if(M)return;M=!0,i(Z);let ue;try{ue=JSON.stringify(Ie)}catch(Et){Ce("unclonable",Et);return}if(typeof ue!="string"){Ce("unclonable");return}let fe=ue.length;try{fe=w.encode(ue).length}catch{}if(fe>262144){Ce("oversize",void 0,fe);return}se(["ok",fe,ue])},Ie=>{M||(M=!0,i(Z),Ce("snapshot_error",Ie))})};let C=null;try{C=Q?.holdForIme()??null}catch{}if(C===null)N();else{R=!0,P({__frame_hot_held:!0,gen:ie},B);const M=()=>{R=!1,N()};C.then(M,M)}},Fn=n=>{if(!z||J||q===null||n.gen!==D)return;let u=null;try{u=Ot(A,o&&{k:o.k,g:n.gen})}catch{}if(u!==null&&u.gen!==n.gen){u=null;try{A?.removeItem(Fe(o?.k))}catch{}}m=u?.data??{},te=It(He(u?.from??n.from),He(n.from)),u!==null&&(D=u.gen),J=!0,z=!1,ce(K,Ft(u),!0),ge(!0)},rr=n=>{const u=L,d=b.entry;let y="",N,C=null;try{if(y=location.href,N=E.state,C=Ct(y,u,n),C!==null)if(k(N,"",C),location.pathname.startsWith("/_f/"+n+"/"))C=location.href;else return{failed:"navigate event canceled"}}catch(M){return{failed:Ne(M)}}L=b.ver=n,b.priors.push(u)>8&&b.priors.splice(1,1);try{b.entry=Ct(d,u,n)??d}catch{}return[C,u,d,y,N]},Hn=({from:n,to:u})=>{let d,y;if(!st(u.ver))d="adopt_failed",y="not a version path segment";else if(u.ver===L)d="adopted";else if(!L||n.ver!==L)d="stale";else{const C=rr(u.ver);"failed"in C?(d="adopt_failed",y=C.failed):d=C[0]===null?"adopt_skipped":"adopted"}y!==void 0&&_(`claude.hot: could not move this page's URL to its new version folder /_f/${u.ver}/ (${y})`);const N={__frame_hot_readdressed:!0,to:u.ver,at:L,outcome:d};P(N,B)};let rt=0;const jn=n=>{const u=S;if(u===null||n.id<=rt)return;rt=n.id;const d=Q?.assess;if(n.preflight===void 0||d===void 0){nr(n,u);return}let y=!1;const N=Z=>{y||(y=!0,i(M),n.id===rt&&nr(n,u,Z))},C=()=>N(d.timeout(n)),M=a(C,Lr+100);d.run(n,window).then(N,C)},nr=(n,u,d)=>{let y,N=!1,C=!1,M,Z,Ie=null;const ue=I=>{if(C)return!1;if(M!==void 0&&M!==I)return _(`claude.hot: u.${I}() ignored - u.${M}() was called first`),!1;const de=M===void 0;return M=I,de},fe=I=>{M="restart",_(`claude.hot: ${I} - restarting`)},Et=()=>{if(!ue("adopt")||n.id!==rt)return;const I=n.to.ver;if(nt.required!=="none"){fe(`u.adopt() needs required 'none', it is '${nt.required}'`);return}if(!st(I)){fe("u.adopt() cannot address this version");return}if(!L||I===L)return;const de=rr(I);if("failed"in de){Z="adopt_failed",fe(`adopt_failed ${de.failed}; URL not changed`);return}const[ae,St,Dn,ar,Un]=de;ae===null?(Z="adopt_skipped",_(`claude.hot: adopt_skipped - page already left /_f/${St}/; URL not changed, update still applied`)):Z="adopted",Ie=()=>{if(L===I){if(ae!==null)try{if(location.href!==ae)_("claude.hot: adopt_revert_skipped - update not applied; URL left where the page navigated");else{if(k(Un,"",ar),location.href!==ar){_("claude.hot: adopt_revert_failed navigate event canceled - URL still at the new version");return}Z="adopt_reverted",_("claude.hot: adopt_reverted - adopt() was called but the handler threw; URL restored")}}catch(Wn){_(`claude.hot: adopt_revert_failed ${Ne(Wn)} - URL still at the new version`);return}L=b.ver=St,b.entry=Dn,b.priors[b.priors.length-1]===St&&b.priors.pop(),ae===null&&(Z=void 0)}}},nt=Object.freeze({from:{ver:n.from.ver,seq:n.from.seq},to:{ver:n.to.ver,seq:n.to.seq},changed:jr(n.changed),required:n.required,deadline:n.deadline,adopt:Et,defer(){return ue("defer")&&nt.deadline.now&&fe("u.defer() past the deadline"),Mt},restart(I){return ue("restart"),M==="restart"&&!C&&(y??=ke(I?.note),N||=I?.required==="hard-reload"),Mt},...d?.update}),Bn=(I,de)=>{C=!0,I==="threw"?(Ie?.(),y??=Ne(de).toLowerCase()):M===void 0&&_(I==="timeout"?"claude.hot: accept handler did not answer in time - restarting":"claude.hot: accept handler settled without defer/restart/adopt - restarting");const ae={__frame_hot_verdict:!0,id:n.id};ae.verdict=I==="threw"||M===void 0||M==="restart"?"restart":M==="adopt"?"applied":"deferred",ae.verdict==="restart"&&(N&&(ae.required="hard-reload"),y!==void 0&&(ae.note=y)),Z!==void 0&&(ae.verdict==="applied"||Z!=="adopted")&&(ae.adopt=Z),P(Object.assign(ae,d?.verdict),B)};let or=!1;const bt=(I,de)=>or?!1:(or=!0,i(qn),Bn(I,de),!0),qn=a(()=>bt("timeout"),n.verdictTimeoutMs);Promise.resolve().then(()=>u(nt)).then(()=>bt("settled"),I=>{!bt("threw",I)&&M==="adopt"&&Me({note:Ne(I).toLowerCase()}),_("claude.hot: accept",Ne(I))})};try{t.hot===void 0&&Object.defineProperty(t,"hot",{value:Qe,writable:!1,configurable:!1,enumerable:!1})}catch{}return{hot:Qe,boot:b,afterConnect(){he=!0,(e!==null||q!==null)&&xe()},onInit(n,u){B=u,U=!0;const d=Lt(n)?n:null;d?.phase==="final"&&e!==null&&e.gen===d.gen?(J=!0,te=It(te,He(d.from)),et()):(z=d?.phase==="pending",Oe(z),J=!z,D=d?.gen??0,te=He(d?.from)),$(),O&&a(()=>{g||(g=!0,$())},kr),z&&q!==null&&P({__frame_hot_ready:!0,gen:D},u),X!==void 0&&(Me(X),X=void 0),ge()},onNoInit(){U=!0,Oe(!1),J=!0,ge()},onShell(n){return n?.__frame_revealed===!0?(wt(),!1):Or(n)?(In(n),!0):Nr(n)?(Fn(n),!0):Br(n)?(jn(n),!0):qr(n)?(Hn(n),!0):!1},attachExtras(n){Q=n,Ze(),n.assess&&$()},inSlot:()=>Fe(F)}}var xr=256;function lt(t,e,r){for(const o of t)r(o)&&t.delete(o);t.size>=xr&&!t.has(e)&&t.delete(t.values().next().value),t.add(e)}function je(t,e,r,o){try{const a=t[e];if(typeof a!="function")return;t[e]=function(...i){if(o){let f;try{f=o(this)}catch{}if(f!==void 0)return f}const c=a.apply(this,i);try{r?.(this)}catch{}return c}}catch{}}var Kr=()=>{},ct;function zr(){if(ct)return ct;const t={media:new Set,contexts:new Set,wakeLocks:new Set,gate:null,refuse:null,onStart:null,onStop:null};ct=t;const e=c=>t.gate?.(c),r=c=>{t.onStop?.(c)},o=window.HTMLMediaElement?.prototype;o&&(je(o,"play",c=>{lt(t.media,c,f=>f.paused),t.onStart?.(c)},e),je(o,"pause",r));const a=window.AudioContext,i=window.AudioNode?.prototype;a&&i&&(je(i,"connect",c=>{const f=c.context;f instanceof a&&(lt(t.contexts,f,w=>w.state==="closed"),t.onStart?.(f))}),je(a.prototype,"resume",void 0,e),je(a.prototype,"suspend",r));try{const c=window.WakeLock?.prototype,f=c?.request;c&&typeof f=="function"&&(c.request=function(...w){if(t.refuse)return t.refuse();const E=f.apply(this,w);return Promise.resolve(E).then(k=>{lt(t.wakeLocks,k,_=>_.released),t.onStart?.(k)},Kr),E})}catch{}return t}function Gr(t){let e=window;for(let r=0;e.parent&&e.parent!==e&&r<8;r++)if(e=e.parent,t(e))return!0;return!1}function $r(){let t=null;const e=()=>t??parent,r=o=>t?o===t:Gr(a=>a===o);return{post(o,a){if(t){e().postMessage(o,a);return}let i=parent;for(let c=0;c<8&&(i.postMessage(o,a),!(!i.parent||i.parent===i));c++)i=i.parent},on(o){const a=i=>{const c=i.source;r(c)&&o(i.data,i.origin,i.isTrusted,()=>{t??=c})};return addEventListener("message",a),()=>removeEventListener("message",a)},line(o,a){const i=o.map(()=>new MessageChannel);return i.forEach(({port1:c,port2:f},w)=>{c.onmessage=E=>a(E.data);try{parent.postMessage({__frame_read_line:!0},o[w],[f])}catch{}}),c=>i.forEach(f=>f.port1.postMessage(c))},port:o=>({post(a,i){if(i?.activation){e().postMessage(a,{targetOrigin:o,includeUserActivation:!0,...i.transfer&&{transfer:i.transfer}});return}if(i?.transfer){e().postMessage(a,o,i.transfer);return}e().postMessage(a,o)},on(a,i){const c=f=>{r(f.source)&&f.origin===o&&a(f.data,f)};return addEventListener("message",c,i),()=>removeEventListener("message",c,i)}})}}function Vr(){const t={post:()=>{},on:()=>()=>{}};return{...t,line:()=>t.post,port:()=>t}}function Yr(t){const e=[],r=t(a=>{const i=a.id-1;e[i]?.(a),e[i]=void 0}),o=a=>new Promise((i,c)=>r({...a,id:e.push(({blob:f,code:w="unavailable",bytes:E})=>f?i(f):c({code:w,bytes:E,message:"read failed"}))}));return{readAsset:async(a,i)=>o({asset:typeof a=="string"?a:"",max:Number(i?.maxBytes)}),readPhoto:a=>o({photo:a})}}var Jr=500,Xr=2e4,Qr="data-token-reads",Zr="data-frame-refused-watch",en="data-frame-unsupported",tn=/(?:^|\s)stylesheet(?:\s|$)/i;function rn(t,e){let r="";if(t instanceof HTMLScriptElement?r=t.src:t instanceof HTMLLinkElement&&tn.test(t.rel)&&(r=t.href),!r)return null;try{const o=new URL(r);return o.origin===location.origin&&o.pathname.startsWith(e)?o.origin+o.pathname:null}catch{return null}}function nn(t,e,r){if(!t||e!=="query")return;const o="/_f/"+t+"/";document.documentElement.setAttribute(Zr,"");const a=location.href,i=fetch,c=setTimeout,f={method:"HEAD",cache:"no-store",credentials:"same-origin"},w=b=>b.ok||b.status===304;let E=!1,k=!1;const _=()=>removeEventListener("error",A,!0),L=async b=>{const F=await i(b,f);if(w(F))k=!0;else if(F.status===403){const H=await i(a,f);if(w(H)){const m=(await i(b,f)).status;m===403?(k=!0,document.documentElement.setAttribute(en,""),r()):m<500&&(k=!0)}else H.status>=400&&H.status<500&&(k=!0)}},A=b=>{if(k||E)return;if(document.documentElement.hasAttribute(Qr)){k=!0,_();return}const F=rn(b.target,o);F&&(E=!0,c(()=>{L(F).catch(()=>{}).finally(()=>{E=!1,k&&_()})},Jr))};addEventListener("error",A,!0),addEventListener("load",_,{once:!0}),c(_,Xr)}var Ht="__frame_scroll",jt="__frame_scroll_framed",on=150,an=310,sn=160,ln=3e4,Bt="p,h1,h2,h3,h4,h5,h6,li,pre,blockquote,tr,dt,dd,figcaption,summary",qt=()=>innerWidth<=an&&innerHeight<=sn,Dt=t=>{const e=document.createTreeWalker(t,NodeFilter.SHOW_TEXT);let r="";for(;r.length<600&&e.nextNode();)r+=e.currentNode.nodeValue.slice(0,600-r.length);const o=r.replace(/\s+/g," ").trim().slice(0,120);let a=2166136261;for(let i=0;i<o.length;i++)a=Math.imul(a^o.charCodeAt(i),16777619);return o.length>11?a>>>0||1:0},Ut=t=>{for(let e=t;e&&e!==document.scrollingElement;e=e.parentElement){const r=getComputedStyle(e).position;if(r==="fixed"||r==="sticky"||e!==t&&e.scrollTop)return!1}return!0},cn=()=>{const t=[],e=[];try{for(let r=0;r<16;r++){const o=document.elementFromPoint(innerWidth/(r%2?4:2),innerHeight*(r>>1)/8+1);let a=o?.closest(Bt)??o;for(;a&&!a.matches(Bt)&&![...a.childNodes].some(c=>c.nodeType===3&&c.nodeValue?.trim());)a=a.parentElement;const i=a&&!e.includes(a)?Dt(a):0;i&&!t.some(c=>c[0]===i&&c[2]===a.tagName)&&Ut(a)&&(e.push(a),t.push([i,Math.round(a.getBoundingClientRect().top),a.tagName]))}}catch{}return t.sort((r,o)=>+(r[1]<0)-+(o[1]<0)),t.length?t.slice(0,3):void 0},un=t=>{try{for(const[e,r,o]of t.a??[]){const a=document.getElementsByTagName(o);let i;for(let f=0;f<a.length&&a.length<5e3;f++)Dt(a[f])===e&&(i=i===void 0||i?.contains(a[f])?a[f]:null);const c=i?.getBoundingClientRect();if(c?.height&&i.checkVisibility?.()!==!1&&Ut(i)&&isFinite(r))return Math.max(0,Math.round(scrollY+c.top-r))}}catch{}return t.y};function fn(){try{const t=location.ancestorOrigins;return t&&(origin==="null"||t[0]!==origin)?{frame:null}:{frame:frameElement??null,nested:t&&t[1]===origin}}catch{return{frame:null}}}function dn(t){const e=t===void 0?Ht:Ht+":"+t,{frame:r,nested:o}=fn(),a=r!==null,i=()=>{try{return r.inert===!0||(o??!!r?.ownerDocument.defaultView?.frameElement)}catch{return!0}};let c;const f=()=>{if(c===void 0)try{c=location.pathname.replace(/^\/_f\/[^/]{1,128}\//,"")}catch{c=null}return c};let w;try{w=/^\/_f\/[^/]+\/(.*?)(index\.html)?$/.exec(location.pathname)?.[1]||void 0}catch{}let E=0,k=!1,_=!1,L=!1,A={y:0},b=null;const F=S=>{try{if(!a){sessionStorage.setItem(e,JSON.stringify({...S,p:w}));return}const j=f();j!==null&&!i()&&sessionStorage.setItem(jt,JSON.stringify({...S,p:j}))}catch{}},H=S=>{if(clearTimeout(E),b===null)return;const j=b;b=null,F({y:j,a:S&&j>0?cn():void 0})},m=()=>{if(k){k=!1;return}_=!0,b=scrollY,clearTimeout(E),E=setTimeout(H,on,!0)};try{addEventListener("scroll",m,{passive:!0}),addEventListener("pagehide",()=>H())}catch{}let te=!1;const D=()=>{if(a&&i())return null;const S=a?jt:e;let j;try{j=sessionStorage.getItem(S)}catch{return null}if(j===null)return null;let x;try{x=JSON.parse(j)}catch{x=null}const{y:K,a:re,p:be}=x??{};if(!(typeof K=="number"&&Number.isFinite(K)&&K>=0)){try{sessionStorage.removeItem(S)}catch{}return null}if(be!==(a?f():w))return te=!0,null;const ve=X=>Array.isArray(X)&&typeof X[0]=="number"&&Number.isFinite(X[1])&&typeof X[2]=="string";return{y:K,a:Array.isArray(re)&&re.length<4&&re.every(ve)?re:void 0}};let J=!1,z=-1;const U=S=>{try{const j=scrollY,x=un(S);scrollTo({top:x,left:0,behavior:"instant"}),A=qt()?S:{y:x,a:S.a},L=!0,clearTimeout(E),b=null,F(A),z=scrollY,z!==j&&(k=!0);const K=x!==S.y&&document.readyState!=="complete";(z!==x||K)&&!J&&(J=!0,addEventListener("load",()=>{try{scrollY===z&&U(D()??A)}catch{}},{once:!0}))}catch{}},B=()=>{try{return!!location.hash}catch{return!0}};let he=!1;const le=()=>{try{if(he||!qt())return;he=!0;const S=Date.now(),j=()=>{try{removeEventListener("resize",j)}catch{}Date.now()-S>ln||_||B()||U(D()??A)};addEventListener("resize",j)}catch{}};let me=!1,q=!1;return{short:()=>J,saved:()=>!!D()?.y,restore(){if(me)return;if(me=!0,!a&&!innerHeight&&addEventListener("resize",()=>document.readyState==="complete"&&document.querySelector(":target")?.scrollIntoView({behavior:"instant"}),{once:!0}),D()===null&&(a||te)){F({y:0});return}if(B()||q&&_)return;const S=D();S!==null&&(U(S),le())},promoted(){if(q||(q=!0,B()))return;const S=D();S!==null?(U(S),le()):L&&U(A)}}}var Wt=37297,pn=2,hn=12e4,mn=["getProgramParameter","getProgramInfoLog","getAttribLocation","getUniformLocation","useProgram","validateProgram","detachShader"];function vn(){const t=performance.now.bind(performance),e=new WeakSet;let r=hn;for(const{prototype:o}of[WebGLRenderingContext,WebGL2RenderingContext]){const a=o,{linkProgram:i,getProgramParameter:c,getExtension:f}=a;o.linkProgram=function(w){const E=f.call(this,"KHR_parallel_shader_compile");i.call(this,w),E&&e.add(w)};for(const w of mn){const E=a[w];a[w]=function(...k){const _=k[0];if(k[1]!==Wt&&e.delete(_)){const L=t()+r;let A=0;for(;t()<L;)if(t()>=A){if(c.call(this,_,Wt)!==!1)break;A=t()+pn}r=L-t()}return E.apply(this,k)}}}}function _n(t,e,r,o){let a=null;try{a=window.trustedTypes?.createPolicy("frame-runtime",{createScriptURL:w=>w})??null}catch{}const i=window.Worker,c=i?.prototype,f=Object.freeze({Worker:i,workerOn:c?.addEventListener,workerPost:c?.postMessage,workerTerminate:c?.terminate,fetch:window.fetch.bind(window),preventDefault:Event.prototype.preventDefault,now:Date.now,policy:a,origins:e});r(t).then(w=>w?.bootTopLevel?w.bootTopLevel(f,o):o.settle()).catch(()=>o.settle())}var zn="modulepreload",Gn=function(t){return"/"+t},$n={},Vn=function(e){return e.pathname.endsWith(".css")},Yn=function(e,r,o){if(r in e)return e[r];const a=o();if(!a){e[r]=void 0;return}const i=a.then(()=>{e[r]=void 0},c=>{throw e[r]=void 0,c});return e[r]=i,i},yn=function(e,r,o){let a=Promise.resolve();function i(c){const f=new Event("vite:preloadError",{cancelable:!0});if(f.payload=c,window.dispatchEvent(f),!f.defaultPrevented)throw c}return a.then(c=>{for(const f of c||[])f.status==="rejected"&&i(f.reason);return e().catch(i)})},gn=window===top,xt=Object.getOwnPropertyDescriptor(window,"claude"),$e=Dr(gn,window.__FRAME_PREAMBLE?.topLevel,xt?.writable===!1),ut=typeof $e=="object"&&$e[0],T=ut?Vr():$r();(function(){const t=Object.defineProperty,e=globalThis,r=["RTCPeerConnection","webkitRTCPeerConnection","RTCDataChannel","RTCIceCandidate","RTCSessionDescription","RTCRtpSender","RTCRtpReceiver"];let o=0;for(let a=0;a<r.length;a++){const i=r[a];try{t(e,i,{value:void 0,writable:!1,configurable:!1})}catch{try{delete e[i]}catch{}try{t(e,i,{value:void 0,writable:!1,configurable:!0})}catch{}}typeof e[i]=="function"&&o++}if(o&&$e==="framed")try{T.post({__frame_rtc_lockdown_failed:o},"*")}catch{}})();var Kt=1e4,wn=35e3,En=2e3,ft=2e3,bn=300,Ve=Object.freeze([...window.__FRAME_PREAMBLE?.origins??["https://claude.ai","https://preview.claude.ai"]]),Sn="https://*.";function zt(t){for(const e of Ve)if(e.endsWith(":*"))try{const r=new URL(t);if(`${r.protocol}//${r.hostname}:*`===e)return!0}catch{}else if(e.startsWith(Sn)){if(kn(e.slice(10),t))return!0}else if(t===e)return!0;return!1}function kn(t,e){if(!/^[a-z0-9-]+(\.[a-z0-9-]+)+$/.test(t))return!1;let r;try{r=new URL(e)}catch{return!1}if(r.protocol!=="https:"||r.port!==""||r.origin!==e)return!1;const o=r.hostname;if(!o.endsWith(`.${t}`))return!1;const a=o.slice(0,o.length-t.length-1);return/^[a-z0-9-]+$/.test(a)}var Be=Object.freeze({...window.__FRAME_PREAMBLE?.capabilities}),qe=window.__FRAME_PREAMBLE?.transforms,dt=window.__FRAME_PREAMBLE?.comments,pt=window.__FRAME_PREAMBLE?.translate,Te=ir(window.__FRAME_PREAMBLE?.cred),Gt=(()=>{try{const[t]=performance.getEntriesByType("navigation"),e=t?.serverTiming?.find(r=>r.name==="frame-cred-exp");return e!==void 0&&/^\d{1,15}$/.test(e.description)?sr(Number(e.description)):void 0}catch{return}})();function $t(t){return yn(()=>import("/_runtime/"+t),void 0)}var Ye=new Set,Vt=setTimeout,Rn=fetch,Tn=AbortController,Ln=800+800*Math.random(),An=3e3,Je=null,Yt=new Map;function Pn(t,e){let r=Yt.get(t);return r||Yt.set(t,r=Mn(t,e)),r}function Mn(t,e){if(Je?.has(t))return Promise.resolve("csp");if(navigator.onLine===!1)return Promise.resolve("offline");const r=new Tn;let o=!1;return Vt(()=>{o=!0,r.abort()},An),Rn("/_runtime/"+t,{signal:r.signal}).then(a=>(r.abort(),a.ok?/javascript/i.test(a.headers.get("content-type")??"")?e instanceof Error&&/:\d+:\d+\)?$/m.test(e.stack??"")?"eval":"served":"mime":"http"),()=>o?"timeout":Je?.has(t)?"csp":"net")}function Le(t){if(!Je){const e=Je=new Set;try{document.addEventListener("securitypolicyviolation",r=>{const o=/\/_runtime\/([^/?#]+)/.exec(r.blockedURI);o&&r.disposition!=="report"&&e.add(o[1])})}catch{}}return $t(t).catch(()=>new Promise(e=>Vt(e,Ln)).then(()=>$t(t+"?r=1")).then(e=>(e!==void 0&&Ye.add(t),e)))}function Jt(t,e,r){return{contract:t.contract,changes:new Set(t.changes??[]),flags:new Set(t.flags??[]),capabilities:t.capabilities??{},capBudgets:t.capBudgets??{},brokerGen:t.brokerGen,transforms:new Map,shellOrigin:e,shell:r,mount:gt,pipe:()=>({wrap:(o,a)=>(...i)=>{try{return a(...i)}catch(c){return Promise.reject(c)}}})}}var Ae=null,ee=null,Ee=[];function Xt(t,e,r){try{Object.defineProperty(t,e,{value:r,writable:!1,configurable:!1,enumerable:!0})}catch{try{Object.defineProperty(t,e,{value:r,writable:!1,configurable:!0,enumerable:!0})}catch{}}}var ht=!1;function Qt(t){if(t.hostBackground===!0)return 0;const e=t.hostBackgroundPaceMs;return typeof e=="number"&&e>0&&e<1/0?e:void 0}function Zt(t){const e=document.documentElement;t==="light"||t==="dark"?(e.dataset.theme=t,e.style.colorScheme=t,ht=!0):ht&&(delete e.dataset.theme,e.style.colorScheme="",ht=!1)}var pe=new Map,On=(t,e)=>Array.isArray(t)&&t.includes(e),mt=null;function vt(){let t;const e={u:new Promise(r=>{t=r}),r:r=>{e.done=!0,t(r)},done:!1,nulled:!1};return e}function De(t,e){t.nulled=!0,t.ver=e,t.r(null)}function _t(t,e){for(const[r,o]of pe)o.done||(e&&o.asked?e(r,o):De(o,t))}function er(){for(const t of pe.values())if(t.asked&&!t.done)return!0;return!1}var Nn=Object.freeze(Object.assign(Object.create(null),{call:Function.prototype.call,apply:Function.prototype.apply,bind:Function.prototype.bind})),yt=!1,gt=(t,e)=>{let r=pe.get(t);if(r?.nulled&&yt)r=vt(),pe.set(t,r);else if(!r||r.done){r?.nulled&&ee&&T.post({__frame_cap_telemetry:{kind:"cap-load-error",cap:t,phase:"install"}},ee);return}const o=typeof e=="function"?Object.setPrototypeOf(e,Nn):Object.assign(Object.create(null),e);typeof o.then=="function"&&delete o.then,r.want=void 0,r.r(Object.freeze(o))};function tr(){const t=xt?.value??{};Xt(window,"claude",t);for(const e of Object.keys(Be)){if(t[e]!==void 0){Xt(t,e,t[e]);continue}pe.set(e,vt())}if(t.use===void 0){const e=r=>{if(typeof r!="string"||!Object.hasOwn(Be,r))return Promise.resolve(null);let o=pe.get(r);return o?(mt&&(o.nulled||o.want!==void 0)&&(o=mt(r,o)),o.asked=!0,o.u):Promise.resolve(t[r]??null)};try{Object.defineProperty(t,"use",{value:e,writable:!0,configurable:!0,enumerable:!1})}catch{}}return t}function Cn(t){const e=performance.now()+bn,r=t?"__frameWait":"__frameSize";(window[r]=()=>{(t?Math.abs(innerWidth-t)>1:!innerWidth)&&performance.now()<e&&document.write(`<script src=${URL.createObjectURL(new Blob(["document.currentScript.remove();",r,"()"]))}><\/script>`)})()}if($e==="framed"){let t;const e=qe&&Re.test(qe)?Le(qe).catch(l=>{t={f:qe,e:l}}):Promise.resolve(void 0),r=l=>{if(l.type==="auxclick"&&l.button!==1)return;const h=l.target,g=h&&h.closest?h.closest("a[href],area[href]"):null;if(!g)return;const O=g.getAttribute("href");if(!O)return;let W;try{W=new URL(O,document.baseURI)}catch{return}if((W.protocol==="http:"||W.protocol==="https:")&&W.origin!==location.origin){l.preventDefault();const P=(g.getAttribute("target")??"").toLowerCase(),G=l.type==="auxclick"||l.metaKey||l.ctrlKey||l.shiftKey||l.altKey||!["","_self","_top","_parent"].includes(P);T.post({__frame_nav:!0,url:W.href,newTab:G},"*")}};addEventListener("click",r,!0),addEventListener("auxclick",r,!0);const o={},a=l=>{l.isTrusted&&(o.pointer=!0)},i=l=>{l.isTrusted&&(o.click=!0)};addEventListener("pointermove",a,{capture:!0,passive:!0}),addEventListener("click",i,{capture:!0,passive:!0});const c={cb:null};addEventListener("keydown",l=>c.cb?.(l),!0);const f={cb:null};addEventListener("keydown",l=>f.cb?.(l));const w=zr();e.then(l=>l?.installEscapeForward?.(c,h=>{ee&&T.post(h,ee)})),e.then(l=>{try{l?.installFocusKeep?.()}catch{}}),e.then(l=>{try{l?.installLightDark?.()}catch{}}),e.then(l=>{if(!l?.wireNav)return;const h=T.port("*");l.wireNav(h,()=>m&&Object.hasOwn(m,"nativeNewTab")?m.nativeNewTab:void 0),removeEventListener("click",r,!0),removeEventListener("auxclick",r,!0),removeEventListener("pointermove",a,!0),removeEventListener("click",i,!0),l.wireEngagement?.(o,h,w)});let E=null;try{E=dn(br(window.name))}catch{}try{const{wide:l}=JSON.parse(window.name);l&&window.credentialless&&vn(),(l||Te!=="ticket"&&!innerWidth)&&Cn(l)}catch{}const k=document.readyState==="loading"?new Promise(l=>document.addEventListener("DOMContentLoaded",()=>l(),{once:!0})):Promise.resolve();let _="dcl",L=!1;k.then(()=>{L=!0});let A=null,b=null;try{b=Sr(window.name),A=Ot(null,b)}catch{}const F=tr();let H=null;try{H=Wr(F,A,{post:(l,h)=>T.post(l,h),dcl:k},b)}catch{}e.then(l=>{try{H&&l?.installHotExtras?.(H)}catch{}});let m=null,te=null,D=0;const J=T.on((l,h,g,O)=>{zt(h)&&ur(l)&&(O(),m=l.__frame_init,ee=h,J(),clearTimeout(D),te?.())});let z;if(Te==="ticket")try{const l=Yr(h=>T.line(Ve.filter(g=>!g.includes("*")),h));z=l.readPhoto,Reflect.defineProperty(F,"readAsset",{value:l.readAsset})}catch{}if(Te){const l=Gt===void 0?{__frame_cred:Te}:{__frame_cred:Te,exp:Gt};for(const h of Ve)try{h.includes("*")||T.post(l,h)}catch{}}T.post({__frame_connect:!0},"*");try{H?.afterConnect()}catch{}const U=setTimeout,B=clearTimeout,he=()=>new Promise(l=>U(l,0));let le=()=>NaN,me=()=>[];try{le=performance.now.bind(performance),me=performance.getEntriesByType.bind(performance)}catch{}let q=0,S=null;const j=()=>{try{T.post({__frame_alive:!0},"*"),S&&!m&&!L&&!er()&&le()<wn&&(S(),T.post({__frame_init_wait:!0},"*"))}catch{}q=U(j,En)},x=()=>B(q);addEventListener("load",x,{once:!0});const K=new Promise(l=>{te=l,S=()=>{B(D),D=U(()=>{S=null,J(),l()},Kt)},S()});j();const re=new WeakSet;addEventListener("error",l=>{l.target&&re.add(l.target)},!0);const be=l=>{Ee&&Ee.length<20&&(Ee[Ee.length]=l)};addEventListener("error",be),addEventListener("unhandledrejection",be);try{nn(Nt(),Te,()=>{e.then(l=>{try{l?.drawRefusedNotice?.()}catch{}})})}catch{}const ve=()=>{let l=[];try{l=[...document.querySelectorAll("link[rel~=stylesheet]:not([rel~=alternate])")].filter(g=>!g.sheet&&!g.disabled&&!re.has(g)&&g.getAttribute("href")&&URL.canParse(g.href)&&(!g.media||matchMedia(g.media).matches))}catch{}let h=l.length;return h===0?Promise.resolve():new Promise(g=>{try{const O=ft-le();O>0&&(_="sheets");const W=U(g,O>0?O<ft?O:ft:0),P=()=>{--h===0&&(B(W),g())};for(const G of l)G.addEventListener("load",P,{once:!0}),G.addEventListener("error",P,{once:!0})}catch{g()}})};k.then(()=>{try{E?.restore()}catch{}});const X=Promise.all([K,e]).then(l=>new Promise(h=>{m?.showWhileLoading&&!E?.saved()&&l[1]?.watchFirstView?.(h)})),Q=Promise.all([K,Promise.race([k,X]),e]).then(l=>{if(!m||!ee)return;const h=Qt(m),g=m.hostOverlays===!0;if(!g&&!h)return;const O=l[2],W=$=>{try{return $?.()===!0}catch{return!1}},P={cover:W(O?.declaresCover),...m.hostSides===!0&&{sides:W(O?.declaresSides)},...O?.answerLayoutCheck&&{checks:!0},...W(O?.declaresNoJump)&&{noJump:!0}};if(g&&T.post({__frame_layout:P},ee),h===void 0)return;const G=ee;return he().then(ve).then(()=>{try{O?.watchBackground?.($=>T.post({__frame_layout:{...P,background:$}},G),h)}catch{}})}),_e={cb:null};T.on((l,h)=>{if(zt(h)&&fr(l)){try{E?.promoted()}catch{}_e.seen=!0,_e.cb?.()}}),K.then(async()=>{if(!m||!ee){Ee=void 0,_t();try{H?.onNoInit()}catch{}return}if(Zt(m.theme),m.hostVisible===!1&&e.then(s=>s?.applyHostVisible?.(!1,w)),m.hostKeys!==void 0){const s=ee,v=m.hostKeys;e.then(p=>p?.installHostKeyForward?.(f,v,R=>T.post(R,s),T.port(s)))}try{H?.onInit(m.hot,ee)}catch{}const l=ee,h=T.port(l),g=(s,v)=>T.post({__frame_cap_telemetry:{kind:"cap-load-error",cap:s,phase:v}},l),O=(s,v,p)=>{new Promise(R=>R(Pn(v,p))).then(R=>g(s,R),()=>g(s))},W=s=>T.post({__frame_cap_recovered:{cap:s}},l);let P=m.brokerGen;const G=()=>H?.boot.ver??"",$=G(),Se=(s,v)=>{const p=G();B(v.t),v.sent=!0,v.want=p,v.t=U(()=>{v.done||(v.sent=!1,De(v,p))},Kt),T.post({__frame_cap_want:!0,cap:s,ver:p},l)},Xe=(s,v)=>{const p=pe.get(s.cap),R=Be[s.cap];if(!v||!p||p.done||p.want!==s.ver||!Re.test(R))return;if(B(p.t),p.want=void 0,P=s.brokerGen??P,s.ver!==G()){Se(s.cap,p);return}if(!s.grant||s.cap==="network"){De(p,s.ver);return}const oe=Ae,Y=Ae={...oe,capabilities:{...oe.capabilities,[s.cap]:s.grant},capBudgets:{...oe.capBudgets,[s.cap]:{...oe.capBudgets[s.cap],...s.budgets}}};Le(R).then(se=>{Ye.has(R)&&W(s.cap),Y.brokerGen=P,yt=!0;try{se?.install?.(Y)}catch{g(s.cap,"install")}finally{yt=!1}},se=>O(s.cap,R,se)).then(()=>{p.done||De(p,s.ver)})};let ye=!1,Ue=!1;T.on((s,v,p)=>{if(v!==l)return;try{if(H?.onShell(s))return}catch{}if(pr(s)&&Zt(s.__frame_theme.theme),Ir(s)&&Xe(s,p),p&&Fr(s)&&(P=s.brokerGen??P),dr(s)){const Y=s.__frame_host_visible.visible;e.then(se=>se?.applyHostVisible?.(Y,w))}s?.__frame_native_new_tab_off&&delete m?.nativeNewTab,s?.__frame_layout_check&&e.then(Y=>Y?.answerLayoutCheck?.(s,se=>T.post({__frame_layout_verdict:se},l)));const R=s?.__fc_mode;R&&typeof R=="object"&&!ye&&dt&&Re.test(dt)&&(ye=!0,Le(dt).then(Y=>Y.install?.(l,R.on===!0,h)).catch(()=>{}));const oe=s?.__ft_cmd;oe&&typeof oe=="object"&&!Ue&&pt&&Re.test(pt)&&(Ue=!0,Le(pt).then(Y=>Y.install?.(l,oe,h)).catch(()=>{}))});const We=Object.keys(m.capabilities??{}),xe=We.filter(s=>Object.hasOwn(Be,s)).map(s=>[s,Be[s]]).filter(s=>typeof s[1]=="string"&&Re.test(s[1])),ne=l;let Ke=!1,Pe=()=>{};const wt=new Promise(s=>{Pe=()=>{Ke=!0,s()}}),ge=()=>(Ke||(_="caps"),wt),ke=A!==null||Lt(m.hot)||m.hostVisible===!1||m.hostOverlays===!0;L&&(_="init");const Me=Qt(m)!==void 0;X.then(()=>Q).then(()=>L||T.post({__frame_first_view:!0},ne));const Qe=k.then(()=>(Me&&ge(),Me?Q:void 0)).then(()=>ke?ge():he()).then(ve).then(()=>{let s=!0;try{s=ke||er()}catch{}return s?ge():void 0}).then(()=>{x();const s=lr(me,le);let v=!1;try{v=!E?.short()&&!location.hash&&!document.querySelector("iframe,video,object,embed")&&![...document.querySelectorAll("script")].some(p=>p.src&&p.async)&&[...document.querySelectorAll("img")].every(p=>p.complete)}catch{}T.post(s?{__frame_ready:!0,nav:s,gate:_,steady:v}:{__frame_ready:!0,gate:_,steady:v},ne),e.then(p=>{p?.installSizeReporter?.(ne,_e,h),p?.installPaintReporter?.(h),p?.installDrawnReporter?.(h,m?.drawnAtRest===!0)}),e.then(p=>{try{p?.installTabStop?.(R=>T.post(R,ne))}catch{}})}),Ze=await Promise.allSettled(xe.map(([,s])=>Le(s))),ce=await e;if(ce?.buildBoot||(t?O("_transforms",t.f,t.e):g("_transforms")),ce?.buildBoot)try{Ae=ce.buildBoot(m,ce.TRANSFORMS??{},{shellOrigin:ne,mount:gt,shell:h,kept:Ee},s=>T.post({__frame_cap_telemetry:s},ne))}catch{g("_transforms","install"),Ae=Jt(m,ne,h)}else Ae=Jt(m,ne,h);Ee=void 0,ce?.buildBoot&&Ye.has(qe??"")&&W("_transforms");const Oe=Ae;Oe.brokerGen=P;try{z&&(Oe.readPhoto=z)}catch{}try{ce?.installAnchorMirror?.(h)}catch{}Ze.forEach((s,v)=>{const[p,R]=xe[v];if(s.status!=="fulfilled"){O(p,R,s.reason);return}Ye.has(R)&&W(p);try{s.value?.install?.(Oe)}catch{g(p,"install")}});const et=m.capWants===!0,tt=m.usable,ie=s=>!!G()&&On(tt,s)&&!We.includes(s);et&&(mt=(s,v)=>{const p=G();if(!p)return v;if(!v.nulled)return v.want!==p&&Se(s,v),v;if(p===v.ver&&(v.sent||!ie(s)))return v;const R=vt();return pe.set(s,R),Se(s,R),R}),_t($,et?(s,v)=>G()!==$||ie(s)?Se(s,v):De(v,$):void 0),Pe(),await Qe})}else ut&&(tr(),_n(ut,Ve,Le,{settle:_t,mount:gt}))})();</script><!-- /frame-runtime -->
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ferdinant CRM</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&amp;display=swap" rel="stylesheet">
<style>
:root{--bg:#e6ecf0;--panel:#fff;--ink:#10202c;--mut:#5d6f7c;--line:#d5dee5;--a:#2447f5;--b:#f0a42c;--c:#14956f;--r:#e0523f;--soft:#eef2ff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0c141b;--panel:#142029;--ink:#e8eff4;--mut:#8da1af;--line:#243642;--a:#6f89ff;--b:#f5b64e;--c:#3ec99b;--r:#f27a68;--soft:#1a2a4d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0c141b;--panel:#142029;--ink:#e8eff4;--mut:#8da1af;--line:#243642;--a:#6f89ff;--b:#f5b64e;--c:#3ec99b;--r:#f27a68;--soft:#1a2a4d;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:var(--bg);color:var(--ink);font-family:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif;font-size:14px}
.app{height:100%;display:grid;grid-template-rows:auto auto minmax(0,1fr) minmax(0,1fr);gap:12px;padding:14px}
header{display:flex;align-items:center;gap:14px}
.logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:22px;letter-spacing:-.02em}
.logo i{width:34px;height:34px;border-radius:10px 10px 10px 2px;background:var(--a);color:#fff;display:grid;place-items:center;font-style:normal;font-size:19px}
.search{flex:1;max-width:420px;margin-left:12px;background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:9px 12px;color:var(--mut);font:inherit;width:100%}
.sp{flex:1}
.date{color:var(--mut)}
.me{display:flex;align-items:center;gap:8px;font-weight:600}
.av{width:32px;height:32px;border-radius:50%;background:var(--b);color:#10202c;display:grid;place-items:center;font-weight:800}
.kpis{display:grid;grid-template-columns:repeat(6,1fr);gap:12px}
@media (max-width:1300px) and (min-width:1001px){.kpis{grid-template-columns:repeat(3,1fr)}}
.k{position:relative}
.sk{position:absolute;right:12px;top:8px;font-size:30px;font-style:normal;transform:rotate(9deg);filter:drop-shadow(0 2px 2px rgba(0,0,0,.18))}
.k.debt{border-color:var(--r)}.k:nth-child(4){border-color:#7a4cf0}
.k{transition:transform .25s,box-shadow .25s}.k:hover{transform:translateY(-4px);box-shadow:0 10px 24px rgba(16,32,44,.16)}
.kpis .k small,.kpis .k b{margin-right:44px}.k small{display:block}.k b em.u{display:block;margin:2px 0 0}
svg.sk{width:42px;height:42px;font-size:0;transform:rotate(9deg);animation:bob 3.2s ease-in-out infinite}
svg.sk.spin{animation:flip 4s ease-in-out infinite}
svg.sk.warn{animation:warn 1.5s ease-in-out infinite}
@keyframes bob{0%,100%{transform:rotate(9deg) translateY(0)}50%{transform:rotate(-5deg) translateY(-5px)}}
@keyframes flip{0%,65%,100%{transform:rotate(9deg) rotateY(0)}82%{transform:rotate(9deg) rotateY(180deg)}}
@keyframes warn{0%,100%{transform:rotate(0) scale(1);filter:drop-shadow(0 0 0 rgba(224,82,63,0))}50%{transform:rotate(-6deg) scale(1.16);filter:drop-shadow(0 0 10px rgba(224,82,63,.75))}}
@keyframes pop{from{opacity:0;transform:translateY(16px) scale(.95)}to{opacity:1;transform:none}}
@keyframes slide{from{opacity:0;transform:translateX(-14px)}to{opacity:1;transform:none}}
@keyframes dotin{to{transform:scale(1)}}
@keyframes ring{0%{transform:scale(1);opacity:.7}100%{transform:scale(3.2);opacity:0}}
@keyframes sh{to{transform:translateX(100%)}}
.k,.p{animation:pop .6s cubic-bezier(.2,.8,.2,1) backwards}
#tb tr,.m,.tk li,.st{animation:slide .5s ease-out backwards}
.dot{position:absolute;width:10px;height:10px;margin:-5px 0 0 -5px;border-radius:50%;background:var(--panel);border:3px solid var(--a);transform:scale(0);animation:dotin .35s forwards}
.dot.last{background:var(--a)}.dot.last::after{content:"";position:absolute;inset:-3px;border-radius:50%;border:2px solid var(--a);animation:ring 1.8s ease-out infinite 2.6s}
.bar i{position:relative;overflow:hidden}.bar i::after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,transparent,rgba(255,255,255,.5),transparent);transform:translateX(-100%);animation:sh 2.6s infinite 2.2s}
.k{background:var(--panel);border-radius:14px;padding:14px 16px;border-left:5px solid var(--a)}
.k:nth-child(2){border-color:var(--c)}.k:nth-child(3){border-color:var(--b)}.k:nth-child(4){border-color:var(--r)}.k:nth-child(5){border-color:var(--mut)}
.k small{color:var(--mut);font-size:13px}
.k b{display:block;font-size:32px;font-weight:800;letter-spacing:-.03em;line-height:1.1;margin:4px 0;font-variant-numeric:tabular-nums}
.k b em{font-style:normal;font-size:14px;font-weight:600;color:var(--mut);margin-left:3px}
.d{font-size:12.5px;font-weight:600;color:var(--c)}.d.dn{color:var(--r)}
.row{display:grid;gap:12px;min-height:0}
.r1{grid-template-columns:2fr 1fr}.r2{grid-template-columns:1.7fr 1fr 1fr}
.p{background:var(--panel);border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;min-height:0;min-width:0}
.p h2{font-size:15px;font-weight:600;margin-bottom:8px;display:flex;justify-content:space-between;align-items:baseline}
.p h2 span{font-size:12.5px;color:var(--mut);font-weight:400}
.chart{flex:1;position:relative;min-height:0}
.chart svg{position:absolute;inset:0;width:100%;height:100%}
.mo{display:flex;justify-content:space-between;color:var(--mut);font-size:11.5px;margin-top:6px}
.fn{flex:1;display:flex;flex-direction:column;justify-content:space-between;gap:8px}
.st{display:grid;grid-template-columns:1fr auto;gap:2px 8px;font-size:13px}
.st b{font-variant-numeric:tabular-nums}
.bar{grid-column:1/-1;height:12px;border-radius:6px;background:var(--soft);overflow:hidden}
.bar i{display:block;height:100%;width:0;border-radius:6px;background:var(--a);transition:width 1.8s cubic-bezier(.2,.7,.2,1)}
.tb{flex:1;min-height:0;overflow:auto}
table{width:100%;border-collapse:collapse}
td,th{padding:8px 6px;text-align:left;border-bottom:1px solid var(--line);white-space:nowrap}
th{font-weight:400;color:var(--mut);font-size:12.5px}
td:last-child,th:last-child{text-align:right;font-variant-numeric:tabular-nums}
.tag{padding:2px 9px;border-radius:20px;font-size:12px;font-weight:600;background:var(--soft);color:var(--a)}
.tag.w{background:rgba(20,149,111,.15);color:var(--c)}.tag.o{background:rgba(240,164,44,.2);color:#a96a00}
@media (prefers-color-scheme:dark){.tag.o{color:var(--b)}}
.mg{flex:1;display:flex;flex-direction:column;justify-content:space-between;gap:8px;overflow:auto}
.m{display:grid;grid-template-columns:30px 1fr auto;gap:2px 10px;align-items:center}
.m .av{width:30px;height:30px;font-size:18px;grid-row:span 2;background:var(--soft);color:var(--a)}
.m b{font-variant-numeric:tabular-nums;font-size:13px}
.m .bar{grid-column:2/4;height:6px}.m .bar i{background:var(--c)}
.tk{flex:1;list-style:none;padding:0;display:flex;flex-direction:column;justify-content:space-between;gap:6px;overflow:auto}
.tk li{display:flex;gap:10px;align-items:flex-start;cursor:pointer;line-height:1.3}
.tk li span{flex:1}.tk time{color:var(--mut);font-size:12px;white-space:nowrap}
.tk input{accent-color:var(--a);margin-top:2px;width:16px;height:16px}
.tk li.x span{text-decoration:line-through;color:var(--mut)}
@media (max-width:1000px){html,body{height:auto}.app{height:auto}.kpis{grid-template-columns:repeat(2,1fr)}.r1,.r2{grid-template-columns:1fr}.chart{min-height:200px}.search,.date{display:none}.p{min-height:240px}}
@media (prefers-reduced-motion:reduce){*{animation:none!important}.bar i{transition:none}.dot{transform:none}}
:root{--bg:#f2f3f7;--panel:#fff;--ink:#0b0b0f;--mut:#6b6f7b;--line:#e4e6ee;--a:#3b5bff;--b:#f0a42c;--c:#10a37f;--r:#e5484d;--soft:#eef0ff;--g:linear-gradient(135deg,#3b5bff,#8b4dff);--sh:0 1px 2px rgba(0,0,0,.04),0 14px 30px -18px rgba(20,24,60,.3)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#050507;--panel:#101014;--ink:#f4f4f6;--mut:#8b8f9c;--line:#23232b;--a:#7c92ff;--c:#34d3a2;--r:#ff6b6f;--soft:#1b1d33;--sh:0 1px 0 rgba(255,255,255,.03),0 18px 36px -20px rgba(0,0,0,.9)}}
:root[data-theme="dark"]{--bg:#050507;--panel:#101014;--ink:#f4f4f6;--mut:#8b8f9c;--line:#23232b;--a:#7c92ff;--b:#f5b64e;--c:#34d3a2;--r:#ff6b6f;--soft:#1b1d33;--sh:0 1px 0 rgba(255,255,255,.03),0 18px 36px -20px rgba(0,0,0,.9);color-scheme:dark}
:root[data-theme="light"]{--bg:#f2f3f7;--panel:#fff;--ink:#0b0b0f;--mut:#6b6f7b;--line:#e4e6ee;--a:#3b5bff;--b:#f0a42c;--c:#10a37f;--r:#e5484d;--soft:#eef0ff;--sh:0 1px 2px rgba(0,0,0,.04),0 14px 30px -18px rgba(20,24,60,.3);color-scheme:light}
body{display:flex;background:radial-gradient(900px 500px at 85% -10%,rgba(91,110,255,.18),transparent 60%),radial-gradient(700px 500px at 0 110%,rgba(168,85,247,.12),transparent 60%),var(--bg);transition:background .4s,color .4s}
.app{flex:1;min-width:0}
.p,.panel{border:1px solid var(--line);border-radius:18px;box-shadow:var(--sh);transition:background .4s,border-color .4s}
.kpis .k{border:1px solid var(--line);border-radius:18px;box-shadow:var(--sh);background:radial-gradient(170px 120px at 100% 0,color-mix(in srgb,var(--t,var(--a)) 20%,transparent),transparent 70%),var(--panel)}
.k:nth-child(1){--t:#10a37f}.k:nth-child(2){--t:#3b5bff}.k:nth-child(3){--t:#f0a42c}.k:nth-child(4){--t:#7a4cf0}.k:nth-child(5){--t:#ff7a2f}.k:nth-child(6){--t:#e5484d}
.ttl{font-size:26px;font-weight:800;letter-spacing:-.03em;line-height:1.05}.ttl small{display:block;font-size:12.5px;font-weight:400;color:var(--mut);letter-spacing:0;margin-top:2px}
.search{border-radius:14px;background:var(--panel)}
.av{background:var(--g);color:#fff}
.side{width:84px;flex:none;margin:14px 0 14px 14px;border-radius:22px;background:var(--panel);border:1px solid var(--line);box-shadow:var(--sh);display:flex;flex-direction:column;align-items:center;padding:14px 0;gap:6px}
.side .lg{width:46px;height:46px;border-radius:15px 15px 15px 4px;background:var(--g);color:#fff;font-weight:800;font-size:25px;display:grid;place-items:center;margin-bottom:14px;box-shadow:0 10px 20px -6px rgba(91,110,255,.75)}
.side .sp{flex:1}
.nv{width:62px;padding:9px 0 7px;border-radius:15px;border:0;background:none;color:var(--mut);font:inherit;font-size:10.5px;display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer;transition:background .2s,color .2s,transform .2s}
.nv svg{width:22px;height:22px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.nv:hover{background:var(--soft);color:var(--a);transform:translateY(-2px)}
.nv.on{background:var(--g);color:#fff;box-shadow:0 10px 20px -8px rgba(91,110,255,.85)}
.tg{position:relative;width:68px;height:34px;border-radius:20px;border:1px solid var(--line);background:var(--soft);cursor:pointer;padding:0;flex:none}
.tg svg{position:absolute;top:8px;width:16px;height:16px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;z-index:1;transition:color .3s}
.tg .su{left:9px;color:#fff}.tg .mn{right:9px;color:var(--mut)}
.tg .kn{position:absolute;top:3px;left:3px;width:26px;height:26px;border-radius:50%;background:var(--g);transition:transform .4s cubic-bezier(.5,1.6,.4,1)}
.tg[aria-pressed="true"] .kn{transform:translateX(34px)}.tg[aria-pressed="true"] .su{color:var(--mut)}.tg[aria-pressed="true"] .mn{color:#fff}
.tg:focus-visible,.nv:focus-visible{outline:2px solid var(--a);outline-offset:2px}
.toast{position:fixed;left:50%;bottom:24px;transform:translate(-50%,20px);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:12px;opacity:0;transition:.3s;pointer-events:none;z-index:9;font-size:13px}.toast.on{opacity:1;transform:translate(-50%,0)}
@media (max-width:1000px){body{display:block}.side{width:auto;flex-direction:row;margin:10px 10px 0;padding:8px;overflow-x:auto;border-radius:18px}.side .lg{margin:0 6px 0 0;flex:none;width:42px;height:42px}.side .sp{display:none}.nv{flex:none}}
.kpis{grid-template-columns:repeat(3,1fr)}.r2{grid-template-columns:1fr}
.k:nth-child(3){--t:#e5484d}
.kpis .k b{font-size:46px}.kpis .k small{font-size:14px}.kpis .k b em.u{font-size:15px}.kpis .k .d{font-size:13.5px}
svg.sk{width:58px;height:58px}.kpis .k small,.kpis .k b{margin-right:64px}
.kpis .k{display:flex;flex-direction:column;justify-content:center}
@media (max-width:700px){.kpis{grid-template-columns:1fr}.kpis .k b{font-size:38px}}
.app{margin-left:100px}
.side{position:fixed;left:14px;top:14px;bottom:14px;margin:0;width:72px;z-index:20;overflow:hidden;align-items:stretch;padding:14px 10px;transition:width .4s cubic-bezier(.2,.8,.2,1),box-shadow .3s}
.side:hover,.side:focus-within{width:236px;box-shadow:0 30px 60px -20px rgba(20,24,60,.55)}
.lgw{display:flex;align-items:center;gap:12px;padding-left:3px;margin-bottom:14px;white-space:nowrap}
.side .lg{margin:0;flex:none}
.lt{font-weight:800;font-size:21px;letter-spacing:-.02em;opacity:0;transition:opacity .25s}
.side:hover .lt,.side:focus-within .lt{opacity:1;transition-delay:.12s}
.nv{width:100%;height:46px;padding:0 15px;flex-direction:row;justify-content:flex-start;gap:16px;font-size:14px;font-weight:600;white-space:nowrap;overflow:hidden}
.nv:hover{transform:translateX(3px)}
@media (max-width:1000px){.app{margin-left:0}.side,.side:hover,.side:focus-within{position:static;width:auto;margin:10px 10px 0;padding:8px;flex-direction:row;overflow-x:auto;align-items:center}.lgw{margin:0 6px 0 0}.lt{display:none}.nv{width:auto;height:auto;flex:none;flex-direction:column;padding:9px 12px 7px;gap:4px;font-size:10.5px;font-weight:400}.nv:hover{transform:translateY(-2px)}}
.nv .pic{stroke:none;width:24px;height:24px}
.pic rect{transform-box:fill-box;transform-origin:center;animation:tile 2.4s ease-in-out infinite}.pic rect:nth-child(2){animation-delay:.3s}.pic rect:nth-child(3){animation-delay:.6s}.pic rect:nth-child(4){animation-delay:.9s}
@keyframes tile{50%{transform:scale(.84)}}
.nv.on{height:56px}
.tx{display:flex;flex-direction:column;align-items:flex-start;line-height:1.2}.tx small{font-size:10.5px;font-weight:400;opacity:.85}
@media (max-width:1000px){.nv.on{height:auto}.tx small{display:none}}
.nv{padding:0 14px}
@media (min-width:1001px){.side:not(:hover):not(:focus-within) .nv,.side:not(:hover):not(:focus-within) .tx,.side:not(:hover):not(:focus-within) .tx small{font-size:0;gap:0}}
header{position:relative;z-index:25}
.bw{position:relative}
.bell{width:40px;height:40px;border-radius:13px;border:1px solid var(--line);background:var(--panel);color:var(--ink);cursor:pointer;position:relative;display:grid;place-items:center;padding:0;transition:transform .2s,background .2s}.bell:hover{transform:translateY(-2px);background:var(--soft)}.bell:focus-visible{outline:2px solid var(--a);outline-offset:2px}
.bell svg{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;transform-origin:50% 8%;animation:rg 4.5s ease-in-out infinite 2.5s}
@keyframes rg{0%,14%,100%{transform:rotate(0)}2%{transform:rotate(16deg)}4%{transform:rotate(-14deg)}6%{transform:rotate(10deg)}8%{transform:rotate(-7deg)}10%{transform:rotate(3deg)}}
.bell b{position:absolute;top:-6px;right:-6px;min-width:19px;height:19px;border-radius:10px;background:var(--r);color:#fff;font-size:11px;font-weight:700;display:grid;place-items:center;padding:0 4px;border:2px solid var(--bg)}.bell b.z{display:none}
.np{position:absolute;right:0;top:50px;width:350px;max-width:calc(100vw - 28px);background:var(--panel);border:1px solid var(--line);border-radius:18px;box-shadow:0 30px 60px -20px rgba(0,0,0,.5);padding:12px;z-index:30;opacity:0;transform:translateY(-8px) scale(.97);transform-origin:top right;pointer-events:none;transition:opacity .25s,transform .25s}.np.on{opacity:1;transform:none;pointer-events:auto}
.np h3{display:flex;justify-content:space-between;align-items:center;font-size:15px;margin:2px 4px 8px}.np h3 button{border:0;background:none;color:var(--a);font:inherit;font-size:12px;cursor:pointer}
.np ul{list-style:none;padding:0;display:flex;flex-direction:column;gap:4px}
.np li{display:grid;grid-template-columns:34px 1fr;gap:10px;padding:10px 22px 10px 10px;border-radius:12px;font-size:13px;line-height:1.3;position:relative;cursor:pointer}.np li:hover{background:var(--soft)}.np li.u{background:var(--soft)}.np li.u::after{content:"";position:absolute;right:10px;top:14px;width:8px;height:8px;border-radius:50%;background:var(--r)}
.np li small{display:block;color:var(--mut);font-size:11.5px;margin-top:3px}.ni{width:34px;height:34px}
.nv svg{flex:none}.nv .pic{flex:none;min-width:24px}.tx{min-width:0}
.side:hover,.side:focus-within{width:252px}
.gl{height:22px;margin:8px 0 2px;padding:0 14px;font-size:11px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:var(--mut);white-space:nowrap;overflow:hidden;display:flex;align-items:center;flex:none}
.gl::before{content:"";display:none;width:24px;height:2px;border-radius:2px;background:var(--line);margin:0 auto}
@media (min-width:1001px){.side:not(:hover):not(:focus-within) .gl{font-size:0;padding:0}.side:not(:hover):not(:focus-within) .gl::before{display:block}}
@media (max-width:1000px){.gl{display:none}}
@media (min-width:1001px){.side{overflow-x:hidden;overflow-y:auto;scrollbar-width:none}.side::-webkit-scrollbar{display:none}.nv{height:43px}.nv.on{height:54px}.gl{margin-top:6px}}
.app.v-g{grid-template-rows:auto minmax(0,1fr)}
.app.v-g .kpis,.app.v-g .r1,.app.v-g .r2{display:none}
.gv{display:none;min-height:0}.app.v-g .gv{display:flex;flex-direction:column;gap:12px}
.gt{display:flex;gap:10px;align-items:center;flex-wrap:wrap}.chips{display:flex;gap:8px;flex-wrap:wrap}
.ch{border:1px solid var(--line);background:var(--panel);color:var(--mut);border-radius:20px;padding:8px 14px;font:inherit;font-size:13px;cursor:pointer;transition:.2s}.ch b{margin-left:7px;font-weight:700}.ch:hover{color:var(--ink)}.ch.on{background:var(--g);color:#fff;border-color:transparent}
.gs{flex:1;min-width:180px;max-width:360px;margin-left:auto;border:1px solid var(--line);background:var(--panel);color:var(--ink);border-radius:14px;padding:10px 14px;font:inherit;font-size:14px}
.add{border:0;background:var(--g);color:#fff;border-radius:14px;padding:10px 18px;font:inherit;font-weight:600;cursor:pointer;box-shadow:0 10px 20px -10px rgba(91,110,255,.9);transition:transform .2s}.add:hover{transform:translateY(-2px)}
.gg{flex:1;min-height:0;overflow:auto;display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));grid-auto-rows:minmax(210px,1fr);gap:12px;scrollbar-width:thin}
.gc{background:radial-gradient(170px 120px at 100% 0,color-mix(in srgb,var(--t) 20%,transparent),transparent 70%),var(--panel);border:1px solid var(--line);border-radius:18px;box-shadow:var(--sh);padding:16px;display:flex;flex-direction:column;gap:10px;animation:pop .5s cubic-bezier(.2,.8,.2,1) backwards;transition:transform .25s}.gc:hover{transform:translateY(-4px)}
.gh{display:flex;justify-content:space-between;align-items:center;gap:8px}.gc h3{font-size:19px;letter-spacing:-.02em}
.gm{display:flex;align-items:center;gap:8px;color:var(--mut);font-size:13px}.gm i{width:26px;height:26px;border-radius:50%;background:var(--t);color:#fff;display:grid;place-items:center;font-style:normal;font-size:12px;font-weight:700;flex:none}
.gn{margin-top:auto;display:flex;justify-content:space-between;align-items:baseline}.gn b{font-size:30px;font-weight:800;font-variant-numeric:tabular-nums}.gn span{color:var(--mut);font-size:13px}
.gc .bar i{background:var(--t)}
.ga2{display:flex;gap:8px}.ga2 button{flex:1;border:1px solid var(--line);background:var(--soft);color:var(--ink);border-radius:11px;padding:9px;font:inherit;font-size:13px;cursor:pointer;transition:.2s}.ga2 button:hover{background:var(--a);color:#fff}.ga2 .dl:hover{background:var(--r)}
.em{grid-column:1/-1;display:grid;place-items:center;color:var(--mut)}
.md{position:fixed;inset:0;background:rgba(0,0,0,.5);backdrop-filter:blur(4px);display:grid;place-items:center;z-index:50;opacity:0;pointer-events:none;transition:opacity .25s}.md.on{opacity:1;pointer-events:auto}
.mb{width:min(440px,92vw);max-height:94vh;overflow:auto;background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:20px;display:grid;gap:12px;transform:translateY(14px) scale(.97);transition:transform .3s cubic-bezier(.2,.9,.3,1.2);box-shadow:0 40px 80px -20px rgba(0,0,0,.6)}.md.on .mb{transform:none}
.mb h3{font-size:20px}.mb label{display:grid;gap:5px;font-size:12.5px;color:var(--mut)}.mb input,.mb select{border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:11px;padding:10px 12px;font:inherit;font-size:14px;width:100%}
.r2c{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.bt{display:flex;gap:10px;justify-content:flex-end}.bt button{border:1px solid var(--line);background:none;color:var(--ink);border-radius:12px;padding:10px 16px;font:inherit;cursor:pointer}.bt .add{border:0;color:#fff;background:var(--g)}
.nv.on:not(:has(.tx)){height:43px}
.gg{grid-template-columns:repeat(auto-fill,minmax(250px,290px));grid-auto-rows:218px;align-content:start;justify-content:start;gap:14px}
.gc{padding:14px;gap:8px;border-radius:16px}.gc h3{font-size:17px}.gn b{font-size:26px}.ga2 button{padding:7px}.gm{font-size:12.5px}
@media (min-width:1001px){.app{transition:margin-left .4s cubic-bezier(.2,.8,.2,1)}.side:hover~.app,.side:focus-within~.app{margin-left:278px}}
.gg{grid-auto-rows:186px}
.gc{position:relative}.gc:has(.mw.on){z-index:5}
.gh h3{flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.mw{position:relative;flex:none}
.dots{width:28px;height:28px;border-radius:9px;border:0;background:none;color:var(--mut);cursor:pointer;display:grid;place-items:center;transition:.2s;padding:0}.dots:hover,.mw.on .dots{background:var(--soft);color:var(--ink)}
.dots svg{width:18px;height:18px;fill:currentColor}
.mn2{position:absolute;right:0;top:32px;min-width:150px;background:var(--panel);border:1px solid var(--line);border-radius:12px;box-shadow:0 18px 40px -12px rgba(0,0,0,.5);padding:5px;opacity:0;transform:translateY(-6px) scale(.96);transform-origin:top right;pointer-events:none;transition:opacity .2s,transform .2s;z-index:6}.mw.on .mn2{opacity:1;transform:none;pointer-events:auto}
.mn2 button{display:block;width:100%;text-align:left;border:0;background:none;color:var(--ink);font:inherit;font-size:13.5px;padding:9px 11px;border-radius:8px;cursor:pointer}.mn2 button:hover{background:var(--soft)}.mn2 .dl{color:var(--r)}.mn2 .dl:hover{background:rgba(229,72,77,.13)}
.app.v-k{grid-template-rows:auto minmax(0,1fr)}
.app.v-k .kpis,.app.v-k .r1,.app.v-k .r2{display:none}
.kv{display:none;min-height:0}.app.v-k .kv{display:flex;flex-direction:column;gap:12px}
.kg{flex:1;min-height:0;overflow:auto;display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,290px));grid-auto-rows:300px;gap:16px;align-content:start;justify-content:start;scrollbar-width:thin;padding:4px 2px}
.cc{position:relative;background:var(--panel);border:1px solid var(--line);border-radius:22px;box-shadow:var(--sh);padding:10px;display:flex;flex-direction:column;animation:pop .5s cubic-bezier(.2,.8,.2,1) backwards;transition:transform .3s,box-shadow .3s}
.cc:hover{transform:translateY(-5px);box-shadow:0 26px 44px -22px rgba(20,24,60,.55)}.cc:has(.mw.on){z-index:5}
.cv{height:156px;border-radius:15px;overflow:hidden;flex:none;transition:height .45s cubic-bezier(.2,.8,.2,1),margin .45s}.cv svg{width:100%;height:100%;display:block}
.cc:hover .cv{height:0;margin-bottom:-4px}
.cm{position:absolute;right:18px;top:18px;z-index:3}.cm .dots{width:26px;height:26px;background:rgba(255,255,255,.93);color:#10202c;box-shadow:0 2px 8px rgba(0,0,0,.22)}.cm .dots:hover{background:#fff}
.cb{padding:12px 6px 0;flex:1;min-height:0;display:flex;flex-direction:column}
.cmeta{font-size:12px;color:var(--mut);display:flex;gap:6px;align-items:center;padding-right:34px}.cmeta i{width:7px;height:7px;border-radius:50%;background:var(--c);display:inline-block}
.cb h3{font-size:18px;letter-spacing:-.02em;margin-top:6px;line-height:1.2}
.cd{max-height:0;opacity:0;overflow:hidden;transition:max-height .45s,opacity .35s,margin .45s,padding .45s;border-top:1px solid var(--line);margin-top:0;padding-top:0;border-top-color:transparent}
.cc:hover .cd{max-height:140px;opacity:1;margin-top:10px;padding-top:10px;border-top-color:var(--line)}
.cd p{font-size:13px;color:var(--mut);line-height:1.4}
.tgs{display:flex;gap:6px;flex-wrap:wrap;margin-top:10px}.tgs span{border:1px solid var(--line);border-radius:8px;padding:3px 9px;font-size:12px}
.cf{display:flex;justify-content:space-between;align-items:center;padding:10px 6px 4px;flex:none;margin-top:auto}
.avs{display:flex;align-items:center}.avs i{width:30px;height:30px;border-radius:50%;border:2px solid var(--panel);margin-left:-9px;display:grid;place-items:center;font-style:normal;font-size:12px;font-weight:700;color:#fff}.avs i:first-child{margin-left:0}.avs b{margin-left:8px;font-size:13px;color:var(--mut);font-weight:600}
.bds{display:flex;gap:6px}.bds span{width:38px;height:38px;border-radius:12px;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:13px;font-weight:800;line-height:1;color:#fff}.bds small{font-size:9px;font-weight:500;opacity:.8;margin-top:2px}
.bds span:first-child{background:var(--ink);color:var(--bg)}.bds span:last-child{background:linear-gradient(135deg,#ff7a2f,#e5484d)}
.cv{height:0;margin-bottom:-4px}
.cd{max-height:140px;opacity:1;margin-top:10px;padding-top:10px;border-top-color:var(--line)}
.cc:hover .cv{height:156px;margin-bottom:0}
.cc:hover .cd{max-height:0;opacity:0;margin-top:0;padding-top:0;border-top-color:transparent}
.pbtn svg{animation:none}
@media print{
  :root,:root[data-theme="dark"],:root[data-theme="light"]{--bg:#fff;--panel:#fff;--ink:#000;--mut:#555;--line:#d0d4de;--soft:#f1f3f9;--sh:none;color-scheme:light}
  *{-webkit-print-color-adjust:exact;print-color-adjust:exact;animation:none!important;transition:none!important}
  html,body{height:auto;background:#fff!important;display:block}
  .side,.tg,.bw,.pbtn,.search,.add,.gs,.gt,.chips,.cm,.dots,.mw,.toast,.md{display:none!important}
  .app{margin:0!important;height:auto;display:block;padding:0}
  header{margin-bottom:12px}
  .kpis{grid-template-columns:repeat(3,1fr)!important;margin-bottom:12px}
  .row{margin-bottom:12px}.r1{grid-template-columns:1.6fr 1fr}.chart{min-height:200px}
  .p,.k,.gc,.cc{break-inside:avoid;box-shadow:none!important}
  .tb,.gg,.kg{overflow:visible}
  .kg{grid-auto-rows:auto}.cv{height:120px!important;margin-bottom:6px!important}.cd{max-height:none!important;opacity:1!important;margin-top:8px!important;padding-top:8px!important;border-top-color:var(--line)!important}
}
.gc,.cc{cursor:pointer}
.dmb{width:min(500px,94vw)}
.dh{display:flex;justify-content:space-between;gap:10px;align-items:flex-start}.dh small{color:var(--mut);display:block;margin-top:3px;font-size:12.5px;line-height:1.35}
.dx{border:0;background:var(--soft);color:var(--ink);width:32px;height:32px;border-radius:10px;cursor:pointer;font-size:20px;line-height:1;flex:none}.dx:hover{background:var(--r);color:#fff}
.dcr{display:flex;justify-content:space-between;align-items:center;font-size:13px;color:var(--mut);margin-bottom:6px}.dcr b{color:var(--ink);font-size:18px}
.dls{list-style:none;padding:0;margin:0;display:flex;flex-direction:column;gap:6px;max-height:250px;min-height:70px;overflow:auto}
.dls li{display:flex;gap:10px;align-items:center;padding:8px 10px;border-radius:12px;background:var(--soft);animation:slide .3s ease-out}.dls li i{width:30px;height:30px;border-radius:50%;display:grid;place-items:center;color:#fff;font-style:normal;font-weight:700;font-size:13px;flex:none}.dls li b{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:14px}.dls li span{color:var(--mut);font-size:12.5px}
.dls li.dem{display:block;text-align:center;color:var(--mut);background:none;border:1px dashed var(--line);padding:22px 10px;font-size:13.5px}
.dform{display:grid;grid-template-columns:1fr 1fr auto;gap:8px}.dform .add:disabled,.dform input:disabled{opacity:.5;cursor:not-allowed}
@media (max-width:520px){.dform{grid-template-columns:1fr}}
.sdel{border:0;background:none;color:var(--mut);width:28px;height:28px;border-radius:8px;cursor:pointer;font-size:19px;line-height:1;flex:none;opacity:.55;transition:.2s}.dls li:hover .sdel{opacity:1}.sdel:hover{background:rgba(229,72,77,.16);color:var(--r)}
.md:has(.dmb){background:var(--bg)}
.dmb{width:100%;height:100%;max-height:none;border:0;border-radius:0;box-shadow:none;display:flex;flex-direction:column;gap:16px;padding:calc(26px + env(safe-area-inset-top,0px)) clamp(18px,5vw,72px) calc(22px + env(safe-area-inset-bottom,0px));background:radial-gradient(900px 500px at 85% -10%,rgba(91,110,255,.16),transparent 60%),var(--bg)}
.dmb .dh h3{font-size:clamp(26px,3.4vw,38px);letter-spacing:-.03em}.dmb .dh small{font-size:14px}
.dmb .dx{width:42px;height:42px;font-size:26px;border-radius:13px}
.dmb .dcr{font-size:15px}.dmb .dcr b{font-size:30px}
.dmb .bar{height:12px}
.dls{flex:1;max-height:none;min-height:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:10px;align-content:start}
.dls li{padding:12px 14px;background:var(--panel);border:1px solid var(--line);box-shadow:var(--sh)}.dls li i{width:38px;height:38px;font-size:16px}.dls li b{font-size:15px}
.dls li.dem{grid-column:1/-1;display:grid;place-items:center;min-height:200px;font-size:15px}
.dform{max-width:860px;width:100%;margin:0 auto;padding:12px;border:1px solid var(--line);background:var(--panel);border-radius:18px;box-shadow:var(--sh)}
.dmb{transform:scale(.98)}.md.on .dmb{transform:none}
.dhr{display:flex;gap:10px;align-items:center}.dh{flex-wrap:wrap}
.dhr .add{padding:11px 22px;font-size:14.5px}.add:disabled{opacity:.5;cursor:not-allowed;transform:none}
.dmb .dform{max-width:none;margin:0}.dform:not(.on){display:none}.dform.on{display:grid;animation:pop .3s cubic-bezier(.2,.8,.2,1)}
#dform{z-index:60}.acard{width:min(540px,94vw)}
.ah{display:flex;align-items:center;gap:12px}.ah h3{font-size:21px}.ah small{color:var(--mut);font-size:12.5px;display:block;margin-top:2px}
.aic{width:46px;height:46px;border-radius:15px;background:var(--g);color:#fff;font-size:28px;display:grid;place-items:center;box-shadow:0 10px 20px -8px rgba(91,110,255,.85);flex:none}
.tag.r{background:rgba(229,72,77,.15);color:var(--r)}
.sd{flex:1;min-width:0;display:flex;flex-direction:column;gap:2px}.dls li .sd b{flex:none}.sd em{font-style:normal;color:var(--mut);font-size:12px;opacity:.85;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.dls li .sd span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.app.v-s{grid-template-rows:auto minmax(0,1fr)}
.app.v-s .kpis,.app.v-s .r1,.app.v-s .r2{display:none}
.sv{display:none;min-height:0}.app.v-s .sv{display:flex;flex-direction:column;gap:12px}
.sg{flex:1;min-height:0;overflow:auto;display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,290px));grid-auto-rows:168px;gap:14px;align-content:start;justify-content:start;scrollbar-width:thin;padding:2px}
.sc{position:relative;background:radial-gradient(150px 100px at 100% 0,color-mix(in srgb,var(--t) 16%,transparent),transparent 70%),var(--panel);border:1px solid var(--line);border-radius:16px;box-shadow:var(--sh);padding:14px;display:flex;flex-direction:column;gap:9px;animation:pop .5s cubic-bezier(.2,.8,.2,1) backwards;transition:transform .25s}.sc:hover{transform:translateY(-4px)}.sc:has(.mw.on){z-index:5}
.sh{display:flex;align-items:center;gap:10px}.sa{width:40px;height:40px;border-radius:13px;background:var(--t);color:#fff;display:grid;place-items:center;font-style:normal;font-weight:800;font-size:17px;flex:none}
.sn{flex:1;min-width:0;display:flex;flex-direction:column}.sn b{font-size:15.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.sn span{font-size:12.5px;color:var(--mut)}
.sm{display:flex;align-items:center;justify-content:space-between;gap:8px;font-size:12.5px}.sm .src{display:flex;gap:6px;align-items:center;min-width:0}.sm .src span:last-child{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sm2{font-size:12.5px;color:var(--mut);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sc{cursor:pointer}#sdm{z-index:55}.scard{width:min(520px,94vw)}
.sdh{display:flex;align-items:center;gap:14px}.sdh>div{flex:1;min-width:0}.sdh h3{font-size:22px;overflow-wrap:anywhere}.sdh small{color:var(--mut);display:block;margin-top:2px;font-size:13px}
.sa.big{width:60px;height:60px;border-radius:18px;font-size:26px;background:var(--t,var(--a));flex:none}
.sdg{display:grid;grid-template-columns:1fr 1fr;gap:8px}.sdi{background:var(--soft);border-radius:12px;padding:10px 12px;display:flex;flex-direction:column;gap:3px;min-width:0}.sdi small{color:var(--mut);font-size:11.5px}.sdi b{font-size:14px;overflow-wrap:anywhere}.sdi:last-child{grid-column:1/-1}
.bt .sdbtn{border:1px solid var(--line);background:var(--soft);color:var(--ink);border-radius:12px;padding:10px 18px;font:inherit;font-weight:600;cursor:pointer;transition:.2s}.bt .sdbtn:hover{background:var(--a);color:#fff;border-color:transparent}.bt .sdbtn.red{color:var(--r)}.bt .sdbtn.red:hover{background:var(--r);color:#fff}
.pg{display:flex;justify-content:space-between;align-items:center;flex:none;gap:10px;flex-wrap:wrap;min-height:36px}.pgi{color:var(--mut);font-size:13px}.pgb{display:flex;gap:6px;align-items:center}
.pgn{min-width:36px;height:36px;border-radius:11px;border:1px solid var(--line);background:var(--panel);color:var(--ink);font:inherit;font-size:14px;cursor:pointer;transition:.2s;padding:0 8px}.pgn:hover:not(:disabled){background:var(--soft);color:var(--a)}.pgn.on{background:var(--g);color:#fff;border-color:transparent}.pgn:disabled{opacity:.4;cursor:not-allowed}.pgd{color:var(--mut);padding:0 4px}
.sm3{font-size:12.5px;font-weight:600}.sm3.dn{color:var(--r)}.sm3.ok{color:var(--c)}.sm3.nu{color:var(--mut);font-weight:400}
.sdi.sdw{grid-column:1/-1}.sdi.dbt b{font-size:19px}
.toast{z-index:200}#trm{z-index:70}.tcard{width:min(460px,94vw)}.scard .bt{flex-wrap:wrap}
.tinfo{background:var(--soft);border-radius:12px;padding:10px 12px;font-size:13px;color:var(--mut);line-height:1.5}.tinfo b{color:var(--ink)}
.hl{display:flex;flex-direction:column;gap:4px;max-height:96px;overflow:auto}.hl div{display:flex;justify-content:space-between;font-size:13px}.hl div span{color:var(--mut)}.hl div b{color:var(--c);font-size:13px}
.gc .bar,#dc .bar{display:none}
.md:has(.scard){background:var(--bg)}
.scard{width:100%;height:100%;max-height:none;border:0;border-radius:0;box-shadow:none;display:flex;flex-direction:column;gap:18px;overflow:auto;padding:calc(26px + env(safe-area-inset-top,0px)) clamp(18px,5vw,72px) calc(22px + env(safe-area-inset-bottom,0px));background:radial-gradient(900px 500px at 85% -10%,rgba(91,110,255,.16),transparent 60%),var(--bg);transform:scale(.98)}
.md.on .scard{transform:none}
.scard .sdh{gap:18px}.scard .sa.big{width:84px;height:84px;border-radius:24px;font-size:36px}
.scard .sdh h3{font-size:clamp(26px,3.4vw,38px);letter-spacing:-.03em}.scard .sdh small{font-size:15px}
.scard .dx{width:42px;height:42px;font-size:26px;border-radius:13px}
.scard .bt{order:1;justify-content:flex-start;flex-wrap:wrap}.scard .bt .sdbtn{padding:12px 22px;font-size:15px}
.scard .sdg{order:2;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
.scard .sdi{padding:14px 16px;background:var(--panel);border:1px solid var(--line);box-shadow:var(--sh);border-radius:16px}
.scard .sdi b{font-size:16px}.scard .sdi.dbt b{font-size:26px}.scard .sdi.sdw{grid-column:1/-1}
.scard .hl{max-height:none}
.scard{gap:20px}
.scard .sdh{position:relative;overflow:hidden;border-radius:28px;padding:30px clamp(18px,3vw,38px);background:var(--g);color:#fff;box-shadow:0 30px 60px -28px rgba(91,110,255,.85);align-items:center;flex:none}
.scard .sdh::before{content:"";position:absolute;right:-70px;top:-90px;width:300px;height:300px;border-radius:50%;background:rgba(255,255,255,.14)}
.scard .sdh::after{content:"";position:absolute;right:160px;bottom:-120px;width:230px;height:230px;border-radius:50%;background:rgba(0,0,0,.14)}
.scard .sdh>*{position:relative;z-index:1}.scard .sdh h3{color:#fff}.scard .sdh small{color:rgba(255,255,255,.85)}
.scard .sa.big{width:92px;height:92px;border-radius:28px;background:rgba(255,255,255,.22);backdrop-filter:blur(6px);border:1px solid rgba(255,255,255,.4);color:#fff;font-size:40px;box-shadow:0 14px 30px -12px rgba(0,0,0,.4)}
.scard .dx{background:rgba(255,255,255,.22);color:#fff;align-self:flex-start;backdrop-filter:blur(6px)}.scard .dx:hover{background:rgba(255,255,255,.42);color:#fff}
.sh-chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}.chip{background:rgba(255,255,255,.2);border:1px solid rgba(255,255,255,.32);padding:5px 12px;border-radius:20px;font-size:12.5px;font-weight:600;backdrop-filter:blur(6px)}.chip.st{background:#fff;color:#10202c;border:0}.chip.st.w{color:#0b7a5d}.chip.st.o{color:#a96a00}.chip.st.r{color:#c4322f}
.scard .bt .sdbtn{border-radius:14px;padding:12px 22px;font-weight:700;background:var(--panel);box-shadow:var(--sh)}
.scard .bt #sdpay,.scard .bt #sdpay:hover{background:linear-gradient(135deg,#10a37f,#0b8a8a);color:#fff;border-color:transparent}.scard .bt #sdpay{box-shadow:0 12px 24px -12px rgba(16,163,127,.9)}.scard .bt #sdpay:hover{filter:brightness(1.1)}
.scard .sdg{display:flex;flex-direction:column;gap:16px;grid-template-columns:none}
.sx-stats{display:grid;grid-template-columns:200px repeat(3,minmax(0,1fr));gap:14px}
.sx-ring{position:relative;background:var(--panel);border:1px solid var(--line);border-radius:22px;box-shadow:var(--sh);display:grid;place-items:center;padding:14px;animation:pop .5s backwards}
.sx-ring svg{width:150px;height:150px}.rb{fill:none;stroke:var(--soft);stroke-width:10}.rf{fill:none;stroke-width:10;stroke-linecap:round;transform:rotate(-90deg);transform-origin:60px 60px;transition:stroke-dashoffset 1.4s cubic-bezier(.2,.8,.2,1),stroke .4s}
.rt{position:absolute;text-align:center}.rt b{font-size:32px;font-weight:800;letter-spacing:-.03em}.rt small{display:block;color:var(--mut);font-size:11.5px}
.sx-card{background:var(--panel);border:1px solid var(--line);border-radius:22px;box-shadow:var(--sh);padding:18px;display:flex;flex-direction:column;gap:6px;position:relative;overflow:hidden;animation:pop .5s backwards}
.sx-card::after{content:"";position:absolute;right:-30px;top:-30px;width:120px;height:120px;border-radius:50%;background:color-mix(in srgb,var(--t) 16%,transparent)}
.ii{width:42px;height:42px;border-radius:14px;background:var(--t,var(--a));color:#fff;display:grid;place-items:center;flex:none}.ii svg{width:22px;height:22px;fill:none;stroke:currentColor;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.sx-card small{color:var(--mut);font-size:13px;margin-top:4px;position:relative;z-index:1}.sx-card b{font-size:clamp(24px,2.6vw,34px);font-weight:800;letter-spacing:-.03em;line-height:1.1;position:relative;z-index:1;font-variant-numeric:tabular-nums}.sx-card b em{font-style:normal;font-size:13px;color:var(--mut);font-weight:600;margin-left:5px;letter-spacing:0}.sx-card .ii{position:relative;z-index:1}
.sx-cols{display:grid;grid-template-columns:1.2fr 1fr;gap:14px}
.sx-box{background:var(--panel);border:1px solid var(--line);border-radius:22px;box-shadow:var(--sh);padding:18px 20px;animation:pop .5s backwards}.sx-box h4{font-size:15px;margin-bottom:14px}
.sx-list{display:grid;grid-template-columns:1fr 1fr;gap:14px 18px}
.ir{display:flex;gap:12px;align-items:center;min-width:0}.ir .ii{width:38px;height:38px;border-radius:12px;background:var(--soft);color:var(--a)}.ir .ii svg{width:19px;height:19px}.ir small{display:block;color:var(--mut);font-size:11.5px}.ir b{font-size:14.5px;overflow-wrap:anywhere}
.sx-tl{position:relative;display:flex;flex-direction:column;gap:14px;padding-left:26px;max-height:300px;overflow:auto}.sx-tl::before{content:"";position:absolute;left:7px;top:6px;bottom:6px;width:2px;background:var(--line)}
.tli{position:relative;animation:slide .4s ease-out backwards}.tli i{position:absolute;left:-26px;top:3px;width:16px;height:16px;border-radius:50%;background:var(--c);border:3px solid var(--panel);box-shadow:0 0 0 2px var(--c)}.tli b{display:block;font-size:15px;color:var(--c)}.tli small{color:var(--mut);font-size:12.5px}.tl-empty{color:var(--mut);font-size:13.5px;padding:8px 0}
.sx-note p{line-height:1.55;font-size:14.5px}
@media (max-width:900px){.sx-stats{grid-template-columns:1fr 1fr}.sx-ring{grid-column:1/-1}.sx-cols{grid-template-columns:1fr}.scard .sdh{flex-wrap:wrap}}
@media (max-width:600px){.sx-list{grid-template-columns:1fr}.sx-stats{grid-template-columns:1fr}}
.sc.flash{animation:sflash 2.4s ease-out!important}
@keyframes sflash{0%{box-shadow:0 0 0 0 rgba(59,91,255,.75);transform:scale(.97)}35%{box-shadow:0 0 0 9px rgba(59,91,255,.25);transform:scale(1.02)}100%{box-shadow:var(--sh);transform:none}}
#ckm{z-index:90}
.ckw{display:flex;flex-direction:column;align-items:center;gap:14px;max-height:96vh;overflow:auto;padding:12px}
.paper{width:min(360px,92vw);background:#fff;color:#14171f;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;filter:drop-shadow(0 30px 40px rgba(0,0,0,.5))}
.md.on .paper{animation:ckin .55s cubic-bezier(.2,.9,.3,1.2)}
@keyframes ckin{from{opacity:0;transform:translateY(40px) scale(.94)}to{opacity:1;transform:none}}
.zt{height:10px;background:radial-gradient(circle at 8px 0,transparent 6px,#fff 6.5px) 0 0/16px 10px repeat-x}
.zz{height:10px;background:radial-gradient(circle at 8px 100%,transparent 6px,#fff 6.5px) 0 0/16px 10px repeat-x}
.pbody{padding:6px 22px 4px}
.ck-h{text-align:center;padding:6px 0 10px;border-bottom:2px dashed #cfd3dc}.ck-h b{font-size:22px;letter-spacing:.18em;display:block}.ck-h small{color:#6b7280;font-size:11px}
.ck-t{text-align:center;font-weight:700;letter-spacing:.2em;padding:10px 0 6px;font-size:13px}
.ck-m{display:flex;justify-content:space-between;gap:10px;font-size:12.5px;padding:3px 0}.ck-m span{color:#6b7280}.ck-m b{text-align:right}.ck-m b.st{color:#3b5bff}
.ck-c{border:1.5px dashed #cfd3dc;border-radius:10px;padding:8px 11px;margin:9px 0;display:flex;flex-direction:column;gap:1px}.ck-c small{font-size:10px;letter-spacing:.16em;color:#3b5bff;font-weight:700}.ck-c b{font-size:14px}.ck-c span{font-size:11.5px;color:#6b7280}
.ck-big{display:flex;flex-direction:column;align-items:center;padding:10px 0;margin:8px 0;border-top:2px dashed #cfd3dc;border-bottom:2px dashed #cfd3dc}.ck-big span{font-size:11px;color:#6b7280;letter-spacing:.12em}.ck-big b{font-size:26px;color:#0b7a5d;letter-spacing:-.02em}
.ck-bc{display:flex;gap:2px;justify-content:center;height:34px;margin:12px 0 6px;align-items:stretch}.ck-bc i{display:block;background:#14171f}
.ck-f{text-align:center;font-size:11px;color:#6b7280;padding:2px 0 12px}
.ckbt{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}.ckbt button{border:1px solid var(--line);background:var(--panel);color:var(--ink);border-radius:14px;padding:11px 20px;font:inherit;font-weight:700;cursor:pointer}.ckbt .add{border:0;background:var(--g);color:#fff}
.tli{cursor:pointer}.tli::after{content:"Chek";position:absolute;right:0;top:2px;font-size:11px;font-weight:700;color:var(--a);background:var(--soft);padding:3px 10px;border-radius:20px}.tli:hover::after{background:var(--a);color:#fff}
#ckprint{display:none}
@media print{body.pck>*:not(#ckprint){display:none!important}body.pck #ckprint{display:block!important;margin:0 auto;width:340px}body.pck .paper{filter:none;width:100%}}
.app.v-p{grid-template-rows:auto minmax(0,1fr)}
.app.v-p .kpis,.app.v-p .r1,.app.v-p .r2{display:none}
.pv{display:none;min-height:0}.app.v-p .pv{display:flex;flex-direction:column;gap:14px}
.pst{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;flex:none}
.pcd{position:relative;overflow:hidden;background:var(--panel);border:1px solid var(--line);border-radius:20px;box-shadow:var(--sh);padding:16px 18px;display:flex;gap:14px;align-items:center;animation:pop .5s backwards}
.pcd::after{content:"";position:absolute;right:-34px;top:-34px;width:120px;height:120px;border-radius:50%;background:color-mix(in srgb,var(--t) 16%,transparent)}
.pcd .ii{width:50px;height:50px;border-radius:16px;position:relative;z-index:1}.pcd .ii svg{width:25px;height:25px}
.pcd>div{position:relative;z-index:1;min-width:0}.pcd small{color:var(--mut);font-size:13px;display:block}.pcd b{font-size:clamp(22px,2.2vw,30px);font-weight:800;letter-spacing:-.03em;font-variant-numeric:tabular-nums}.pcd em{font-style:normal;font-size:12.5px;color:var(--mut);font-weight:600;margin-left:5px;letter-spacing:0}
.plw{flex:1;min-height:0;display:flex;flex-direction:column;background:var(--panel);border:1px solid var(--line);border-radius:20px;box-shadow:var(--sh);overflow:hidden}
.plh,.pr{display:grid;grid-template-columns:minmax(200px,1.5fr) minmax(150px,1.2fr) minmax(100px,.8fr) minmax(160px,1fr) 120px 112px;gap:12px;align-items:center;padding:0 20px}
.plh{height:44px;color:var(--mut);font-size:12.5px;border-bottom:1px solid var(--line);background:var(--soft);flex:none}
.pl{flex:1;min-height:0;overflow:auto;scrollbar-width:thin}
.pr{min-height:70px;border-bottom:1px solid var(--line);animation:slide .4s ease-out backwards;transition:background .2s}.pr:hover{background:var(--soft)}.pr:last-child{border-bottom:0}
.pc1{display:flex;align-items:center;gap:12px;min-width:0}.pc1 .sn b{font-size:15px}
.pc2{display:flex;flex-direction:column;min-width:0}.pc2 b,.pc2 span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.pc2 b{font-size:14px}.pc2 span{font-size:12.5px;color:var(--mut)}
.pc3 b{font-size:15px;font-variant-numeric:tabular-nums}.pc3 span,.pc4 span{display:block;font-size:12px;color:var(--mut)}
.pc4 b{font-size:15px;font-variant-numeric:tabular-nums}.pc4.dn b{color:var(--r)}.pc4.ok b{color:var(--c)}.pc4.nu b{color:var(--mut)}
.pbtn2{border:0;background:var(--g);color:#fff;border-radius:12px;padding:10px 16px;font:inherit;font-weight:700;cursor:pointer;box-shadow:0 10px 20px -10px rgba(91,110,255,.9);transition:transform .2s;white-space:nowrap}.pbtn2:hover{transform:translateY(-2px)}
@media (max-width:1000px){.pst{grid-template-columns:1fr 1fr}.plh{display:none}.pr{grid-template-columns:1fr 1fr;padding:14px 16px;gap:10px}}
@media (max-width:520px){.pst{grid-template-columns:1fr}}
.sc.pok{box-shadow:inset 4px 0 0 var(--c),var(--sh)}.sc.pno{box-shadow:inset 4px 0 0 var(--r),var(--sh)}
.pbdg{white-space:nowrap;font-weight:700}
.ptabs{display:flex;gap:4px;background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:4px}
.ptb{border:0;background:none;color:var(--mut);font:inherit;font-size:13.5px;font-weight:600;padding:9px 16px;border-radius:10px;cursor:pointer;transition:.2s}.ptb b{margin-left:6px;background:var(--soft);padding:1px 8px;border-radius:10px;font-size:12px;color:var(--ink)}.ptb.on{background:var(--g);color:#fff}.ptb.on b{background:rgba(255,255,255,.25);color:#fff}
.hr{display:grid;grid-template-columns:120px minmax(200px,1.6fr) minmax(130px,1fr) 110px 210px;gap:12px;align-items:center;padding:0 20px}
.hr:not(.hh){min-height:68px;border-bottom:1px solid var(--line);animation:slide .4s ease-out backwards;transition:background .2s}.hr:not(.hh):hover{background:var(--soft)}
.hh{height:44px;color:var(--mut);font-size:12.5px;border-bottom:1px solid var(--line);background:var(--soft);flex:none}
.hc1 b{display:block;font-size:14px}.hc1 span{font-size:12px;color:var(--mut)}.hc2{display:flex;align-items:center;gap:12px;min-width:0}
.hc3{font-weight:800;color:var(--c);font-size:16px;font-variant-numeric:tabular-nums}.hc4{color:var(--mut);font-size:13px}
.hc5{display:flex;gap:8px;justify-content:flex-end}.hbtn{border:1px solid var(--line);background:var(--panel);color:var(--ink);border-radius:10px;padding:8px 14px;font:inherit;font-size:13px;font-weight:600;cursor:pointer;transition:.2s;white-space:nowrap}.hbtn:hover{background:var(--soft);color:var(--a)}.hbtn.red{color:var(--r)}.hbtn.red:hover,.hbtn.conf{background:var(--r);color:#fff;border-color:transparent}
.tdel{position:absolute;right:62px;top:0;border:0;background:var(--soft);color:var(--r);font-weight:700;font-size:13px;line-height:1;padding:4px 9px;border-radius:20px;cursor:pointer}.tdel:hover,.tdel.conf{background:var(--r);color:#fff}
@media (max-width:1000px){.hh{display:none}.hr{grid-template-columns:1fr 1fr;padding:12px 16px}.hc5{grid-column:1/-1;justify-content:flex-start}}
.pv{overflow:auto;scrollbar-width:thin}.pv .plw{min-height:210px}
#hlw,#hpg{display:flex!important}#hpg:empty,#ppg:empty{display:none!important}
.ptitle{font-weight:800;font-size:16px;display:flex;align-items:center;gap:8px;flex:none;margin-bottom:-6px}.ptitle b{background:var(--soft);padding:1px 10px;border-radius:12px;font-size:12.5px;color:var(--ink)}
.app.v-q{grid-template-rows:auto minmax(0,1fr)}
.app.v-q .kpis,.app.v-q .r1,.app.v-q .r2{display:none}
.qv{display:none;min-height:0}.app.v-q .qv{display:flex;flex-direction:column;gap:14px}
.qal{flex:none;border-radius:22px;padding:18px 22px;background:linear-gradient(135deg,#e5484d,#f97316);color:#fff;display:flex;align-items:center;gap:16px;box-shadow:0 22px 44px -24px rgba(229,72,77,.9);position:relative;overflow:hidden;animation:pop .5s backwards;flex-wrap:wrap}
.qal::before{content:"";position:absolute;right:-50px;top:-70px;width:240px;height:240px;border-radius:50%;background:rgba(255,255,255,.14)}.qal>*{position:relative}
.qal .ii{background:rgba(255,255,255,.22);width:54px;height:54px;border-radius:18px;animation:warn 1.6s ease-in-out infinite}.qal .ii svg{width:28px;height:28px}
.qal h3{font-size:19px}.qal small{opacity:.92;font-size:13.5px;display:block;margin-top:3px}
.qal .qbulk{margin-left:auto;border:0;background:#fff;color:#c4322f;font:inherit;font-weight:800;border-radius:14px;padding:12px 20px;cursor:pointer;transition:transform .2s}.qal .qbulk:hover{transform:translateY(-2px)}
.qal.ok{background:linear-gradient(135deg,#10a37f,#0b8a8a);box-shadow:0 22px 44px -24px rgba(16,163,127,.9)}.qal.ok .ii{animation:none}
.qg{flex:1;min-height:0;overflow:auto;display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,330px));grid-auto-rows:268px;gap:14px;align-content:start;justify-content:start;padding:2px;scrollbar-width:thin}
.qc{position:relative;background:radial-gradient(170px 120px at 100% 0,rgba(229,72,77,.16),transparent 70%),var(--panel);border:1px solid var(--line);border-radius:18px;box-shadow:var(--sh);padding:14px;display:flex;flex-direction:column;gap:8px;animation:pop .5s backwards;transition:transform .25s}.qc:hover{transform:translateY(-4px)}.qc.nw{box-shadow:inset 4px 0 0 var(--r),var(--sh)}
.qd{display:flex;align-items:flex-end;justify-content:space-between}.qd small{color:var(--mut);font-size:12px}.qd b{display:block;font-size:26px;font-weight:800;color:var(--r);letter-spacing:-.02em;font-variant-numeric:tabular-nums;line-height:1.1}
.qc .bar{height:8px}.qc .bar i{background:var(--c)}
.qw{font-size:12.5px;display:flex;align-items:center;gap:7px;color:var(--mut)}.qw i{width:8px;height:8px;border-radius:50%;background:var(--r);flex:none}.qw.w i{background:var(--b)}
.qa,.qa3{display:grid;gap:7px}.qa{grid-template-columns:1fr 1fr;margin-top:auto}.qa3{grid-template-columns:1fr 1fr 1fr}
.qc button{border:1px solid var(--line);background:var(--soft);color:var(--ink);border-radius:10px;padding:8px 6px;font:inherit;font-size:12.5px;font-weight:600;cursor:pointer;transition:.2s;white-space:nowrap}.qc button:hover{background:var(--a);color:#fff;border-color:transparent}
.qc .pay{background:var(--g);color:#fff;border:0}.qc .wrn{background:rgba(240,164,44,.18);color:#a96a00;border-color:transparent}:root[data-theme="dark"] .qc .wrn{color:var(--b)}.qc .wrn:hover{background:var(--b);color:#10202c}
.qc .red{color:var(--r)}.qc .red:hover,.qc .conf{background:var(--r);color:#fff;border-color:transparent}
#wm{z-index:80}.wcard{width:min(520px,94vw)}.mb textarea{border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:11px;padding:10px 12px;font:inherit;font-size:14px;width:100%;resize:vertical;line-height:1.45}
.wlast{font-size:12.5px;color:var(--mut)}.bt a.wsms{border:1px solid var(--line);color:var(--ink);border-radius:12px;padding:10px 16px;font:inherit;text-decoration:none;display:inline-grid;place-items:center}.bt a.wsms:hover{background:var(--soft)}
#wm2{z-index:85}.wcard2{width:min(560px,94vw)}
.wseg{display:flex;gap:4px;background:var(--soft);border-radius:14px;padding:4px}.wseg button{flex:1;border:0;background:none;color:var(--mut);font:inherit;font-weight:700;font-size:13px;padding:9px 8px;border-radius:10px;cursor:pointer;transition:.2s}.wseg button.on{background:var(--g);color:#fff}.wseg button:disabled{opacity:.4;cursor:not-allowed}.wseg b{margin-left:5px;opacity:.85}
.wlist{max-height:176px;overflow:auto;display:flex;flex-direction:column;gap:6px;scrollbar-width:thin}
.wl{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:12px;background:var(--soft)}.wl i{width:32px;height:32px;border-radius:10px;background:var(--t);color:#fff;display:grid;place-items:center;font-style:normal;font-weight:700;font-size:13px;flex:none}.wl div{flex:1;min-width:0}.wl b{display:block;font-size:13.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.wl small{color:var(--mut);font-size:12px}.wl em{font-style:normal;font-weight:800;color:var(--r);font-size:13.5px;white-space:nowrap}
.qtw{flex:1;min-height:0;display:flex;flex-direction:column;background:var(--panel);border:1px solid var(--line);border-radius:20px;box-shadow:var(--sh);overflow:hidden;animation:pop .5s backwards}
.qth,.qc{display:grid;grid-template-columns:minmax(200px,1.3fr) minmax(140px,1fr) 150px minmax(170px,1fr) auto auto;gap:12px;align-items:center;padding:0 20px}
.qth{height:44px;background:var(--soft);color:var(--mut);font-size:12.5px;border-bottom:1px solid var(--line);flex:none}
.qg{display:block;grid-template-columns:none;grid-auto-rows:auto;gap:0;padding:0;overflow:auto}
.qc{background:none;border:0;border-bottom:1px solid var(--line);border-radius:0;box-shadow:none;min-height:76px;padding-top:10px;padding-bottom:10px;animation:slide .4s ease-out backwards;transition:background .2s}
.qc:hover{transform:none;background:var(--soft)}.qc.nw{box-shadow:inset 4px 0 0 var(--r)}
.qc .bar{display:none}
.qc .qd{flex-direction:column;align-items:flex-start;gap:1px}.qc .qd>div small{display:none}.qc .qd b{font-size:17px}.qc .qd>small{font-size:11.5px}
.qc .qa,.qc .qa3{display:flex;margin-top:0;gap:7px}.qc button{padding:8px 12px}
@media (max-width:1250px){.qth{display:none}.qc{grid-template-columns:1fr 1fr;padding:14px 16px}.qc .qa,.qc .qa3{grid-column:1/-1}}

.tfull{border:1px dashed var(--line);background:none;color:var(--a);border-radius:10px;padding:9px 12px;font:inherit;font-size:13px;font-weight:600;cursor:pointer;text-align:center}.tfull:hover{background:var(--soft)}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
<symbol id="s-money" viewBox="0 0 48 48"><circle cx="24" cy="24" r="22" fill="#14956f"></circle><circle cx="24" cy="24" r="17" fill="none" stroke="#fff" stroke-opacity=".55" stroke-width="2" stroke-dasharray="3 3"></circle><text x="24" y="32.5" text-anchor="middle" font-size="24" font-weight="800" fill="#fff" font-family="system-ui,sans-serif">$</text></symbol>
<symbol id="s-users" viewBox="0 0 48 48"><circle cx="24" cy="24" r="22" fill="#2447f5"></circle><circle cx="24" cy="17" r="6.5" fill="#fff"></circle><path d="M11.5 37c0-7.5 5.5-12 12.5-12s12.5 4.5 12.5 12z" fill="#fff"></path></symbol>
<symbol id="s-deal" viewBox="0 0 48 48"><circle cx="24" cy="24" r="22" fill="#f0a42c"></circle><path d="M13.5 25l7 7 14-15.5" fill="none" stroke="#fff" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round"></path></symbol>
<symbol id="s-target" viewBox="0 0 48 48"><circle cx="24" cy="24" r="22" fill="#7a4cf0"></circle><circle cx="24" cy="24" r="15" fill="#fff"></circle><circle cx="24" cy="24" r="10" fill="#7a4cf0"></circle><circle cx="24" cy="24" r="4.5" fill="#fff"></circle></symbol>
<symbol id="s-bolt" viewBox="0 0 48 48"><circle cx="24" cy="24" r="22" fill="#ff7a2f"></circle><path d="M27.5 8L14 26.5h9L21 40l13.5-19.5h-9.5z" fill="#fff" stroke="#fff" stroke-width="1.5" stroke-linejoin="round"></path></symbol>
<symbol id="s-debt" viewBox="0 0 48 48"><path d="M24 5L44.5 41H3.5z" fill="#e0523f" stroke="#e0523f" stroke-width="5" stroke-linejoin="round"></path><rect x="21.8" y="17" width="4.4" height="13" rx="2.2" fill="#fff"></rect><circle cx="24" cy="35" r="2.7" fill="#fff"></circle></symbol>
</defs></svg>
<aside class="side">
  <div class="lgw"><div class="lg">F</div><span class="lt">Ferdinant</span></div>
  <div class="gl">Asosiy</div>
  <button class="nv" data-v="d"><svg class="pic" viewBox="0 0 24 24"><rect x="2.5" y="2.5" width="8.5" height="9.5" rx="2.2" fill="#fff"></rect><rect x="13" y="2.5" width="8.5" height="5.5" rx="2.2" fill="#fff" opacity=".7"></rect><rect x="13" y="10.5" width="8.5" height="11" rx="2.2" fill="#fff"></rect><rect x="2.5" y="14.5" width="8.5" height="7" rx="2.2" fill="#fff" opacity=".7"></rect></svg><span class="tx">Dashboard<small>Daromad, mijozlar, qarzdorlik</small></span></button>
  <button class="nv" data-v="g"><svg viewBox="0 0 24 24"><circle cx="8" cy="9" r="3"></circle><circle cx="16.500" cy="9.500" r="2.500"></circle><path d="M2.500 19c0-3.500 2.500-5.500 5.500-5.500s5.500 2 5.500 5.500M14.500 14c3-.5 7 .5 7 5"></path></svg>Guruhlar</button>
  <button class="nv on" data-v="k"><svg viewBox="0 0 24 24"><path d="M3.5 5.5C6 4 9 4.2 12 6.2c3-2 6-2.2 8.5-.7V19c-2.500-1.500-5.500-1.300-8.500.7-3-2-6-2.200-8.500-.7zM12 6.200v13.500"></path></svg>Kurslar</button>
  <button class="nv" data-v="s"><svg viewBox="0 0 24 24"><path d="M2 9l10-5 10 5-10 5zM6 11.500V16c0 1.500 3 3 6 3s6-1.500 6-3v-4.500M22 9v6"></path></svg>O‘quvchilar</button>
  <div class="gl">Moliya</div>
  <button class="nv" data-v="p"><svg viewBox="0 0 24 24"><rect x="3" y="6" width="18" height="13" rx="3"></rect><path d="M3 10.5h18M7 15h4"></path></svg>To‘lovlar</button>
  <button class="nv" data-v="q"><svg viewBox="0 0 24 24"><path d="M12 4l9 16H3zM12 10v4M12 17v.5"></path></svg>Qarzdorlar</button>
  <button class="nv" data-s="Oylik"><svg viewBox="0 0 24 24"><rect x="3" y="6" width="18" height="12" rx="2.500"></rect><circle cx="12" cy="12" r="2.500"></circle><path d="M6.500 12h.01M17.500 12h.01"></path></svg>Oylik</button>
  <div class="gl">Qo‘shimcha</div>
  <button class="nv" data-s="Testlar"><svg viewBox="0 0 24 24"><rect x="5" y="4" width="14" height="17" rx="2.5"></rect><path d="M9 4h6v3H9zM9 14l2 2 4-4"></path></svg>Testlar</button>
  <button class="nv" data-s="Sertifikatlar"><svg viewBox="0 0 24 24"><circle cx="12" cy="9" r="5.5"></circle><path d="M8.5 13.5L7 21l5-3 5 3-1.5-7.5"></path></svg>Sertifikatlar</button>
  <button class="nv" data-s="O‘chirilganlar"><svg viewBox="0 0 24 24"><path d="M4 7h16M10 11v6M14 11v6M6 7l1 13h10l1-13M9 7V4h6v3"></path></svg>O‘chirilganlar</button>
  <div class="sp"></div>
  <button class="nv" data-s="Profil"><svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"></circle><path d="M4 21c0-4.500 3.500-7 8-7s8 2.500 8 7"></path></svg>Profil</button>
</aside>
<div class="toast" id="toast"></div>
<div class="app">
<header>
  <h1 class="ttl"><span id="tt">Kurslar</span><small id="ts">Ferdinant CRM · kurslar katalogi</small></h1>
  <input class="search" placeholder="Mijoz, bitim yoki telefon bo‘yicha qidirish" aria-label="Qidiruv">
  <div class="sp"></div>
  <div class="date" id="date">2026 M12 2</div>
  <button class="tg" id="tg" aria-label="Oq va qora rejimni almashtirish" aria-pressed="true"><span class="kn"></span><svg class="su" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"></circle><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.5 1.5M17.5 17.5L19 19M5 19l1.5-1.5M17.5 6.5L19 5"></path></svg><svg class="mn" viewBox="0 0 24 24"><path d="M20 14.5A8 8 0 019.5 4a8 8 0 1010.5 10.5z"></path></svg></button>
  
  <button class="bell pbtn" id="cp" aria-label="Kodni nusxalash" title="Kodni nusxalash"><svg viewBox="0 0 24 24"><path d="M9 7l-5 5 5 5M15 7l5 5-5 5"></path></svg></button>
  <button class="bell pbtn" id="pr" aria-label="Chop etish" title="Chop etish"><svg viewBox="0 0 24 24"><path d="M7 9V3.500h10V9M7 17H4.500v-7a1 1 0 011-1h13a1 1 0 011 1v7H17M7 14h10v6.500H7z"></path></svg></button>
  <div class="bw"><button class="bell" id="bell" aria-label="Xabarlar" aria-expanded="false"><svg viewBox="0 0 24 24"><path d="M6 17v-6a6 6 0 0112 0v6l2 2H4zM10 21.5h4"></path></svg><b id="bc">4</b></button>
    <div class="np" id="np"><h3>Xabarlar <button id="rd">Hammasini o‘qilgan qilish</button></h3><ul>
      <li class="u"><svg class="ni" aria-hidden="true"><use href="#s-debt"></use></svg><div>Mega Build to‘lovni 3 kundan beri kechiktirmoqda<small>5 daqiqa oldin</small></div></li>
      <li class="u"><svg class="ni" aria-hidden="true"><use href="#s-users"></use></svg><div>Yangi mijoz qo‘shildi: Nur Medical<small>20 daqiqa oldin</small></div></li>
      <li class="u"><svg class="ni" aria-hidden="true"><use href="#s-money"></use></svg><div>Orient Trade to‘lovi qabul qilindi: 84,5 mln so‘m<small>1 soat oldin</small></div></li>
      <li class="u"><svg class="ni" aria-hidden="true"><use href="#s-deal"></use></svg><div>Silk Road Logistics bilan uchrashuv soat 14:00 da<small>2 soat oldin</small></div></li>
    </ul></div></div>
  <div class="me"><div class="av">A</div>Admin</div>
</header>

<section class="kpis">
  <div class="k"><svg class="sk spin" aria-hidden="true"><use href="#s-money"></use></svg><small>Daromad</small><b><span data-n="1248.6" data-d="1">1 248.6</span><em class="u">mln so‘m</em></b><div class="d">+18,4% o‘tgan oyga nisbatan</div></div>
  <div class="k"><svg class="sk" aria-hidden="true"><use href="#s-users"></use></svg><small>Yangi mijozlar</small><b><span data-n="342">342</span></b><div class="d">+46 ta bu hafta</div></div>
  
  
  
  <div class="k debt"><svg class="sk warn" aria-hidden="true"><use href="#s-debt"></use></svg><small>Qarzdorlik</small><b><span data-n="86.4" data-d="1">86.4</span><em class="u">mln so‘m</em></b><div class="d dn">12 ta mijozda muddat o‘tgan</div></div>
</section>

<section class="row r1">
  <div class="p">
    <h2>📈 Oylik daromad <span>2026, mln so‘m</span></h2>
    <div class="chart">
      <svg viewBox="0 0 600 200" preserveAspectRatio="none" aria-hidden="true">
        <defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="var(--a)" stop-opacity=".28"></stop><stop offset="1" stop-color="var(--a)" stop-opacity="0"></stop></linearGradient></defs>
        <path id="area" fill="url(#g)" style="opacity:0;transition:opacity 1s 1.2s" d="M0.0 112.7 L54.5 100.0 L109.1 104.2 L163.6 88.7 L218.2 78.9 L272.7 84.5 L327.3 67.6 L381.8 57.7 L436.4 63.4 L490.9 46.5 L545.5 36.6 L600.0 24.1 L600 200 L0 200 Z"></path>
        <path id="line" fill="none" stroke="var(--a)" stroke-width="3" vector-effect="non-scaling-stroke" stroke-linejoin="round" pathLength="1" stroke-dasharray="1" stroke-dashoffset="1" style="transition:stroke-dashoffset 2s ease" d="M0.0 112.7 L54.5 100.0 L109.1 104.2 L163.6 88.7 L218.2 78.9 L272.7 84.5 L327.3 67.6 L381.8 57.7 L436.4 63.4 L490.9 46.5 L545.5 36.6 L600.0 24.1"></path>
      </svg>
    </div>
    <div class="mo" id="mo"></div>
  </div>
  <div class="p">
    <h2>🧲 Savdo voronkasi <span>bu oy</span></h2>
    <div class="fn" id="fn"></div>
  </div>
</section>

<section class="gv" id="gv">
  <div class="gt"><div class="chips" id="gch"></div><input class="gs" id="gq" placeholder="Guruh, kurs yoki o‘qituvchi qidirish" aria-label="Guruh qidirish"><button class="add" id="ga">+ Yangi guruh</button></div>
  <div class="gg" id="gg"></div>
</section>
<div class="md" id="md"><div class="mb"><h3 id="mh">Yangi guruh</h3>
  <label>Guruh nomi<input id="f1" placeholder="Masalan: Python-10"></label>
  <label>Kurs<select id="f2"><option>Ingliz tili (IELTS)</option><option>Web dasturlash</option><option>Python</option><option>Matematika</option><option>Marketing (SMM)</option><option>Rus tili</option><option>Grafik dizayn</option></select></label>
  <label>O‘qituvchi<input id="f3" placeholder="Ism familiya"></label>
  <div class="r2c"><label>Kunlari<select id="f4"><option>Du-Chor-Ju</option><option>Se-Pay-Shan</option></select></label><label>Vaqti<input id="f5" type="time" value="14:00"></label></div>
  
  <div class="bt"><button id="fc">Bekor qilish</button><button class="add" id="fs">Saqlash</button></div></div></div>
<section class="kv" id="kv">
  <div class="gt"><input class="gs" id="kq" style="margin-left:0" placeholder="Kurs yoki teg bo‘yicha qidirish" aria-label="Kurs qidirish"><button class="add" id="kadd" style="margin-left:auto">+ Yangi kurs</button></div>
  <div class="kg" id="kgd"></div>
</section>
<div class="md" id="mk"><div class="mb"><h3 id="kh">Yangi kurs</h3>
  <label>Kurs nomi<input id="k1" placeholder="Masalan: Grafik dizayn"></label>
  <label>Qisqa tavsif<input id="k2" placeholder="Kurs haqida bir-ikki gap"></label>
  <label>Teglar (vergul bilan)<input id="k3" placeholder="Dizayn, Figma"></label>
  <div class="r2c"><label>Davomiyligi (oy)<input id="k4" type="number" min="1" value="3"></label><label>Narxi (ming so‘m)<input id="k5" type="number" min="0" value="400"></label></div>
  <div class="bt"><button id="kc">Bekor qilish</button><button class="add" id="ks">Saqlash</button></div></div></div>
<div class="md" id="dm"><div class="mb dmb">
  <div class="dh"><div><h3 id="dt">IELTS</h3><small id="ds">Ingliz tili va IELTS imtihoniga tayyorlov: Listening, Reading, Writing, Speaking.</small></div><div class="dhr"><button class="add" id="dopen">+ O‘quvchi qo‘shish</button><button class="dx" id="dx" aria-label="Yopish">×</button></div></div>
  <div id="dc"><div class="dcr"><span><b>0</b> o‘quvchi</span></div></div>
  <ul class="dls" id="dl"><li class="dem">Hozircha o‘quvchi qo‘shilmagan</li></ul>
  
</div></div>
<div class="md" id="dform"><div class="mb acard">
  <div class="ah"><div class="aic">+</div><div><h3 id="ah3">Yangi o‘quvchi</h3><small id="ags"></small></div></div>
  <label id="a8w" style="display:none">Guruh yoki kurs<select id="a8"></select></label>
  <div class="r2c"><label>Ism *<input id="d1" placeholder="Ism"></label><label>Familiya<input id="a2" placeholder="Familiya"></label></div>
  <div class="r2c"><label>Telefon<input id="d2" type="tel" placeholder="+998 90 123 45 67"></label><label>Ota-ona telefoni<input id="a4" type="tel" placeholder="+998 ..."></label></div>
  <div class="r2c"><label>Yoshi<input id="a5" type="number" min="3" max="99" placeholder="16"></label><label>To‘lov (ming so‘m)<input id="a6" type="number" min="0" placeholder="0"></label></div>
  <label id="a9w" style="display:none">Kelishilgan narx (ming so‘m)<input id="a9" type="number" min="0" placeholder="0"></label>
  <label>Izoh<input id="a7" placeholder="Qo‘shimcha ma’lumot"></label>
  <div class="bt"><button id="ac">Bekor qilish</button><button class="add" id="da">Saqlash</button></div>
</div></div>
<section class="sv" id="sv">
  <div class="gt"><div class="chips" id="sch"><button class="ch on" data-f="all">Hammasi<b>11</b></button><button class="ch" data-f="paid">To‘langan<b>2</b></button><button class="ch" data-f="part">Qisman<b>4</b></button><button class="ch" data-f="debt">Qarzdor<b>5</b></button></div><input class="gs" id="sq" placeholder="Ism, telefon yoki guruh bo‘yicha qidirish" aria-label="O‘quvchi qidirish"><button class="add" id="sadd">+ Yangi o‘quvchi</button></div>
  <div class="sg" id="sgd"><div class="em">O‘quvchi topilmadi</div></div>
  <div class="pg" id="spg"></div>
</section>
<div class="md" id="sdm"><div class="mb scard">
  <div class="sdh"><i class="sa big" id="sdav"></i><div><h3 id="sdn"></h3><small id="sdp"></small></div><button class="dx" id="sdx" aria-label="Yopish">×</button></div>
  <div class="sdg" id="sdg"></div>
  <div class="bt"><button class="sdbtn" id="sdpay">+ To‘lov</button><button class="sdbtn" id="sdmv">Ko‘chirish</button><button class="sdbtn" id="sded">Tahrirlash</button><button class="sdbtn red" id="sddl">O‘chirish</button></div>
</div></div>
<div class="md" id="trm"><div class="mb tcard">
  <div class="ah"><div class="aic" id="tic">⇄</div><div><h3 id="trt">Ko‘chirish</h3><small id="trsub"></small></div></div>
  <label id="tw1">Qaysi guruh yoki kursga<select id="t1"></select></label>
  <label id="tw2" style="display:none">To‘lov summasi (ming so‘m)<input id="t2" type="number" min="1" placeholder="0"></label>
  <div class="tinfo" id="tinfo"></div>
  <div class="bt"><button id="trc">Bekor qilish</button><button class="add" id="trs">Saqlash</button></div>
</div></div>
<section class="pv" id="pv">
  <div class="pst" id="pst"></div>
  <div class="gt"><div class="chips" id="pch"></div><input class="gs" id="pqy" placeholder="O‘quvchi ismi, kurs yoki guruh bo‘yicha qidirish" aria-label="To‘lov qidirish"></div>
  <div class="plw"><div class="plh"><span>O‘quvchi</span><span>Kurs / guruh</span><span>To‘langan</span><span>Qarzdorlik</span><span>Holati</span><span></span></div><div class="pl" id="pl"></div></div>
  <div class="pg" id="ppg"></div>
</section>
<section class="qv" id="qv">
  <div class="qal" id="qal"></div>
  <div class="gt"><div class="chips" id="qch"></div><input class="gs" id="qq" placeholder="Qarzdor o‘quvchini qidirish" aria-label="Qarzdor qidirish"></div>
  <div class="qg" id="qg"></div>
  <div class="pg" id="qpg"></div>
</section>
<section class="row r2">
  <div class="p">
    <h2>⚡ So‘nggi bitimlar <span>bugun</span></h2>
    <div class="tb"><table><thead><tr><th>Mijoz</th><th>Bosqich</th><th>Menejer</th><th>Summa, mln</th></tr></thead><tbody id="tb"></tbody></table></div>
  </div>
  <div hidden=""><div id="mg"></div></div>
  <div hidden=""><span id="tc">1 / 5 bajarildi</span><ul id="tk"><li class=""><input type="checkbox"><span>✍️ Orient Trade bilan shartnomani imzolash</span><time>10:00</time></li><li class=""><input type="checkbox"><span>💵 Mega Build uchun narx taklifini yuborish</span><time>11:30</time></li><li class="x"><input type="checkbox" checked=""><span>📞 Silk Road bilan qo‘ng‘iroq</span><time>13:00</time></li><li class=""><input type="checkbox"><span>📬 Yangi lidlarni menejerlarga taqsimlash</span><time>14:30</time></li><li class=""><input type="checkbox"><span>📊 Haftalik hisobotni tayyorlash</span><time>17:00</time></li></ul></div>
</section>
</div>

<script>
var fmt=function(v,d){return v.toLocaleString("en-US",{minimumFractionDigits:d,maximumFractionDigits:d}).replace(/,/g," ")};
var reduce=matchMedia("(prefers-reduced-motion: reduce)").matches;
function count(el,to,d,ms){
  el.textContent=fmt(to,d);
  if(reduce)return;
  var t0=Date.now();
  var id=setInterval(function(){
    var p=Math.min((Date.now()-t0)/ms,1),e=1-Math.pow(1-p,3);
    el.textContent=fmt(to*e,d);
    if(p>=1){clearInterval(id);el.textContent=fmt(to,d)}
  },30);
}
var rev=[620,710,680,790,860,820,940,1010,970,1090,1160,1249];
var months=["Yan","Fev","Mar","Apr","May","Iyn","Iyl","Avg","Sen","Okt","Noy","Dek"];
var funnel=[["👥 Lidlar",1276,100],["📞 Aloqa o‘rnatildi",812,64],["📨 Taklif yuborildi",431,34],["💬 Muzokara",246,19],["🎉 Yopildi",128,10]];
var deals=[["Orient Trade","Yopildi","w","Dilnoza",84.5],["Silk Road Logistics","Muzokara","o","Jasur",132],["Tashkent Foods","Taklif","","Madina",46.2],["Nur Medical","Yopildi","w","Dilnoza",61.8],["Mega Build","Muzokara","o","Bekzod",210],["Zarafshon Textile","Taklif","","Jasur",73.4],["Alfa Group","Yopildi","w","Madina",95]];
var mgr=[["Dilnoza Karimova","🥇",342],["Jasur Aliyev","🥈",298],["Madina Yusupova","🥉",264],["Bekzod Rahimov","⭐",221],["Sardor Tursunov","🚀",124]];
var tasks=[["✍️ Orient Trade bilan shartnomani imzolash","10:00",0],["💵 Mega Build uchun narx taklifini yuborish","11:30",0],["📞 Silk Road bilan qo‘ng‘iroq","13:00",1],["📬 Yangi lidlarni menejerlarga taqsimlash","14:30",0],["📊 Haftalik hisobotni tayyorlash","17:00",0]];

document.getElementById("date").textContent=new Date().toLocaleDateString("uz-UZ",{day:"numeric",month:"long",year:"numeric"});
document.getElementById("mo").innerHTML=months.map(function(m){return"<span>"+m+"</span>"}).join("");

var mx=Math.max.apply(null,rev)*1.08,pts=rev.map(function(v,i){return[i*600/11,200-(v/mx)*190]});
var dLine=pts.map(function(p,i){return(i?"L":"M")+p[0].toFixed(1)+" "+p[1].toFixed(1)}).join(" ");
document.getElementById("line").setAttribute("d",dLine);
document.getElementById("area").setAttribute("d",dLine+" L600 200 L0 200 Z");

document.getElementById("fn").innerHTML=funnel.map(function(f){
  return'<div class="st"><span>'+f[0]+'</span><b data-n="'+f[1]+'">'+f[1]+'</b><div class="bar"><i data-w="'+f[2]+'"></i></div></div>'}).join("");
document.getElementById("tb").innerHTML=deals.map(function(r){
  return"<tr><td>"+r[0]+'</td><td><span class="tag '+r[2]+'">'+r[1]+"</span></td><td>"+r[3]+'</td><td data-n="'+r[4]+'" data-d="1">'+r[4]+'</td></tr>'}).join("");
var topV=mgr[0][2];
document.getElementById("mg").innerHTML=mgr.map(function(m){
  return'<div class="m"><div class="av">'+m[1]+"</div><span>"+m[0]+'</span><b data-n="'+m[2]+'">'+m[2]+'</b><div class="bar"><i data-w="'+(m[2]/topV*100)+'"></i></div></div>'}).join("");

var tk=document.getElementById("tk"),tc=document.getElementById("tc");
function upd(){var d=tk.querySelectorAll("input:checked").length;tc.textContent=d+" / "+tasks.length+" bajarildi"}
tk.innerHTML=tasks.map(function(t){
  return'<li class="'+(t[2]?"x":"")+'"><input type="checkbox" '+(t[2]?"checked":"")+"><span>"+t[0]+"</span><time>"+t[1]+"</time></li>"}).join("");
tk.addEventListener("click",function(e){
  var li=e.target.closest("li");if(!li)return;
  var cb=li.querySelector("input");if(e.target!==cb)cb.checked=!cb.checked;
  li.classList.toggle("x",cb.checked);upd();
});
upd();

requestAnimationFrame(function(){
  document.querySelectorAll("[data-n]").forEach(function(el){
    count(el,parseFloat(el.dataset.n),parseInt(el.dataset.d||0,10),2000);
  });
  document.querySelectorAll("[data-w]").forEach(function(el){el.style.width=el.dataset.w+"%"});
  document.getElementById("line").style.strokeDashoffset=0;
  document.getElementById("area").style.opacity=1;
});
document.querySelectorAll(".k,.p").forEach(function(e,i){e.style.animationDelay=(i*80)+"ms"});
document.querySelectorAll("#tb tr,.m,.tk li,.st").forEach(function(e,i){e.style.animationDelay=(600+(i%7)*90)+"ms"});
var ch=document.querySelector(".chart");
pts.forEach(function(p,i){var d=document.createElement("div");d.className="dot"+(i===pts.length-1?" last":"");d.style.left=(p[0]/6)+"%";d.style.top=(p[1]/2)+"%";d.style.animationDelay=(0.3+i*0.16)+"s";d.title=months[i]+": "+rev[i]+" mln so‘m";ch.appendChild(d)});
var root=document.documentElement,tg=document.getElementById("tg");
function isDark(){var t=root.getAttribute("data-theme");return t?t==="dark":matchMedia("(prefers-color-scheme: dark)").matches}
function setT(t){root.setAttribute("data-theme",t);tg.setAttribute("aria-pressed",t==="dark")}
var saved=null;try{saved=localStorage.getItem("fth")}catch(e){}
setT(saved||(isDark()?"dark":"light"));
tg.addEventListener("click",function(){var t=isDark()?"light":"dark";setT(t);try{localStorage.setItem("fth",t)}catch(e){}});
var toast=document.getElementById("toast"),tm;
document.querySelectorAll(".nv[data-s]").forEach(function(b){b.addEventListener("click",function(){toast.textContent=b.dataset.s+" bo‘limi tez orada qo‘shiladi";toast.classList.add("on");clearTimeout(tm);tm=setTimeout(function(){toast.classList.remove("on")},1800)})});
var bell=document.getElementById("bell"),np=document.getElementById("np"),bc=document.getElementById("bc");
function cnt(){var n=np.querySelectorAll("li.u").length;bc.textContent=n;bc.classList.toggle("z",!n)}
function closeN(){np.classList.remove("on");bell.setAttribute("aria-expanded","false")}
bell.addEventListener("click",function(e){e.stopPropagation();var o=np.classList.toggle("on");bell.setAttribute("aria-expanded",o)});
document.addEventListener("click",function(e){if(!np.contains(e.target))closeN()});
document.addEventListener("keydown",function(e){if(e.key==="Escape")closeN()});
np.addEventListener("click",function(e){var li=e.target.closest("li");if(li){li.classList.remove("u");cnt()}});
document.getElementById("rd").addEventListener("click",function(){np.querySelectorAll("li.u").forEach(function(l){l.classList.remove("u")});cnt()});
cnt();
var app=document.querySelector(".app"),tt=document.getElementById("tt"),ts=document.getElementById("ts");
var gch=document.getElementById("gch"),gg=document.getElementById("gg"),gq=document.getElementById("gq"),md=document.getElementById("md");
function tst(m){toast.textContent=m;toast.classList.add("on");clearTimeout(tm);tm=setTimeout(function(){toast.classList.remove("on")},1900)}
var G=null;try{G=JSON.parse(localStorage.getItem("fgr"))}catch(e){}
if(!Array.isArray(G)||!G.length){G=[
{id:1,name:"IELTS-7 / A",course:"Ingliz tili (IELTS)",teacher:"Dilnoza Karimova",days:"Du-Chor-Ju",time:"09:00",cap:15,n:14,c:0},
{id:2,name:"Frontend-12",course:"Web dasturlash",teacher:"Jasur Aliyev",days:"Se-Pay-Shan",time:"14:00",cap:20,n:17,c:1},
{id:3,name:"Matematika-5",course:"Matematika",teacher:"Madina Yusupova",days:"Du-Chor-Ju",time:"16:00",cap:12,n:12,c:2},
{id:4,name:"Python-9",course:"Python",teacher:"Bekzod Rahimov",days:"Se-Pay-Shan",time:"18:00",cap:18,n:9,c:3},
{id:5,name:"SMM-3",course:"Marketing (SMM)",teacher:"Sardor Tursunov",days:"Se-Pay-Shan",time:"11:00",cap:15,n:6,c:4},
{id:6,name:"Rus tili-2",course:"Rus tili",teacher:"Nilufar Saidova",days:"Du-Chor-Ju",time:"10:30",cap:14,n:13,c:5}]}
G.forEach(function(g){if(g.days!=="Du-Chor-Ju")g.days="Se-Pay-Shan"});
G.forEach(function(g){g.st=g.st||[];g.n=g.st.length;g.cap=999999});
function gsave(){try{localStorage.setItem("fgr",JSON.stringify(G))}catch(e){}}
var flt="all",qry="",COL=["#3b5bff","#10a37f","#f0a42c","#7a4cf0","#ff7a2f","#e5484d"];
var GSL={dj:["D, CH, J","w"],sp:["S, P, Sh","o"]};
function gst(g){return g.days==="Du-Chor-Ju"?"dj":"sp"}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function rend(a){
  var cn={all:G.length,dj:0,sp:0};G.forEach(function(g){cn[gst(g)]++});
  gch.innerHTML=[["all","Hammasi"],["dj","D, CH, J"],["sp","S, P, Sh"]].map(function(c){return'<button class="ch'+(flt===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
  var L=G.filter(function(g){return(flt==="all"||gst(g)===flt)&&(g.name+" "+g.course+" "+g.teacher).toLowerCase().indexOf(qry)>-1});
  gg.innerHTML=L.length?L.map(function(g,i){
    var s=GSL[gst(g)],p=Math.min(100,g.n/g.cap*100);
    return'<div class="gc" data-id="'+g.id+'" style="--t:'+COL[g.c%6]+';'+(a?'animation-delay:'+(i*70)+'ms':'animation:none')+'"><div class="gh"><h3>'+esc(g.name)+'</h3><span class="tag '+s[1]+'">'+s[0]+'</span><div class="mw"><button class="dots" data-a="menu" data-id="'+g.id+'" aria-label="Amallar"><svg viewBox="0 0 24 24"><circle cx="12" cy="5" r="1.8"/><circle cx="12" cy="12" r="1.8"/><circle cx="12" cy="19" r="1.8"/></svg></button><div class="mn2"><button data-a="edit" data-id="'+g.id+'">Tahrirlash</button><button class="dl" data-a="del" data-id="'+g.id+'">O‘chirish</button></div></div></div>'
     +'<div class="gm"><i>'+esc(g.teacher.charAt(0).toUpperCase())+'</i>'+esc(g.teacher)+'</div>'
     +'<div class="gm">'+esc(g.course)+' · '+esc(g.time)+'</div>'
     +'<div class="gn"><b'+(a?' data-n="'+g.n+'">0':'>'+g.n)+'</b><span>/ '+g.cap+' o‘quvchi</span></div>'
     +'<div class="bar"><i '+(a?'data-w="'+p+'"':'style="width:'+p+'%"')+'></i></div>'
     +'</div>'}).join(""):'<div class="em">Guruh topilmadi</div>';
  if(a)requestAnimationFrame(function(){
    gg.querySelectorAll("[data-n]").forEach(function(el){count(el,parseFloat(el.dataset.n),0,900)});
    gg.querySelectorAll("[data-w]").forEach(function(el){el.style.width=el.dataset.w+"%"})});
}
function view(v){
  app.classList.toggle("v-g",v==="g");
  document.querySelectorAll(".nv[data-v]").forEach(function(b){b.classList.toggle("on",b.dataset.v===v)});
  tt.textContent=v==="g"?"Guruhlar":"Dashboard";
  ts.textContent=v==="g"?"Ferdinant CRM · guruhlar boshqaruvi":"Ferdinant CRM · xush kelibsiz, Admin";
  if(v==="g")rend(true);
  else document.querySelectorAll(".kpis [data-n]").forEach(function(el){count(el,parseFloat(el.dataset.n),parseInt(el.dataset.d||0,10),1200)});
}
document.querySelectorAll(".nv[data-v]").forEach(function(b){b.addEventListener("click",function(){view(b.dataset.v)})});
gch.addEventListener("click",function(e){var b=e.target.closest(".ch");if(b){flt=b.dataset.f;rend(true)}});
gq.addEventListener("input",function(){qry=gq.value.trim().toLowerCase();rend(false)});
gg.addEventListener("click",function(e){
  var b=e.target.closest("button[data-a]");if(!b){var cd=e.target.closest(".gc");if(cd&&!e.target.closest(".mw")){closeM();openD("g",+cd.dataset.id)}return}
  var id=+b.dataset.id,g=G.filter(function(x){return x.id===id})[0];if(!g)return;
  if(b.dataset.a==="menu"){var w=b.parentNode,o=w.classList.contains("on");closeM();if(!o)w.classList.add("on");return}
  closeM();
  if(b.dataset.a==="edit"){openM(g);return}
  if(b.dataset.a==="add"){if(g.n>=g.cap){tst(g.name+" to‘lgan");return}g.n++;tst(g.name+": yangi o‘quvchi qo‘shildi")}
  else{G=G.filter(function(x){return x.id!==id});tst(g.name+" o‘chirildi")}
  gsave();rend(false);
});
function f(i){return document.getElementById("f"+i)}
document.getElementById("ga").addEventListener("click",function(){openM(null)});
var eid=null;
function closeM(){document.querySelectorAll(".mw.on").forEach(function(w){w.classList.remove("on")})}
document.addEventListener("click",function(e){if(!e.target.closest(".mw"))closeM()});
function openM(g){eid=g?g.id:null;document.getElementById("mh").textContent=g?"Guruhni tahrirlash":"Yangi guruh";f(1).value=g?g.name:"";f(2).value=g?g.course:f(2).options[0].value;f(3).value=g?g.teacher:"";f(4).value=g?g.days:"Du-Chor-Ju";f(5).value=g?g.time:"14:00";md.classList.add("on");setTimeout(function(){f(1).focus()},60)}
document.getElementById("fc").addEventListener("click",function(){md.classList.remove("on")});
md.addEventListener("click",function(e){if(e.target===md)md.classList.remove("on")});
document.addEventListener("keydown",function(e){if(e.key==="Escape")md.classList.remove("on")});
document.getElementById("fs").addEventListener("click",function(){
  var nm=f(1).value.trim(),th=f(3).value.trim();
  if(!nm||!th){(nm?f(3):f(1)).focus();return}
  var o={name:nm,course:f(2).value,teacher:th,days:f(4).value,time:f(5).value||"10:00",cap:999999};
  if(eid){var g=G.filter(function(x){return x.id===eid})[0];if(g)for(var k in o)g[k]=o[k];gsave();md.classList.remove("on");rend(false);tst("Guruh yangilandi");return}
  o.id=Date.now();o.n=0;o.c=G.length;G.push(o);
  gsave();md.classList.remove("on");flt="all";rend(true);tst("Yangi guruh qo‘shildi");
});
function view(v){
  app.classList.toggle("v-g",v==="g");app.classList.toggle("v-k",v==="k");
  document.querySelectorAll(".nv[data-v]").forEach(function(b){b.classList.toggle("on",b.dataset.v===v)});
  var T={d:["Dashboard","xush kelibsiz, Admin"],g:["Guruhlar","guruhlar boshqaruvi"],k:["Kurslar","kurslar katalogi"]}[v];
  tt.textContent=T[0];ts.textContent="Ferdinant CRM · "+T[1];
  if(v==="g")rend(true);else if(v==="k")krend(true);
  else document.querySelectorAll(".kpis [data-n]").forEach(function(el){count(el,parseFloat(el.dataset.n),parseInt(el.dataset.d||0,10),1200)});
}
var KP=[["#3b5bff","#8b4dff"],["#10a37f","#0b6e8a"],["#f0a42c","#e5484d"],["#7a4cf0","#d946ef"],["#ff7a2f","#f43f5e"],["#06b6d4","#3b5bff"]];
var K=null;try{K=JSON.parse(localStorage.getItem("fkr"))}catch(e){}
if(!Array.isArray(K)||!K.length){K=[
{id:101,name:"IELTS",sym:"IELTS",desc:"Ingliz tili va IELTS imtihoniga tayyorlov: Listening, Reading, Writing, Speaking.",tags:["Ingliz tili","IELTS"],ago:12,m:6,pr:450,n:48,p:0},
{id:102,name:"Web dasturlash",sym:"</>",desc:"HTML, CSS, JavaScript va React asoslaridan real loyihalargacha.",tags:["Frontend","JavaScript"],ago:5,m:8,pr:600,n:62,p:5},
{id:103,name:"Matematika",sym:"∑",desc:"Maktab o‘quvchilari va abituriyentlar uchun chuqurlashtirilgan kurs.",tags:["Abituriyent","Olimpiada"],ago:21,m:10,pr:300,n:36,p:2},
{id:104,name:"Python",sym:"Py",desc:"Dasturlashni noldan boshlash: Python, algoritmlar va kichik loyihalar.",tags:["Dasturlash","Boshlang‘ich"],ago:3,m:5,pr:500,n:41,p:3},
{id:105,name:"Marketing (SMM)",sym:"SMM",desc:"Ijtimoiy tarmoqlarda reklama, kontent reja va targetologiya asoslari.",tags:["Marketing","Reklama"],ago:9,m:3,pr:400,n:27,p:4},
{id:106,name:"Rus tili",sym:"Ру",desc:"Gapirish, yozish va grammatika: boshlang‘ichdan erkin muloqotgacha.",tags:["Til","Rus tili"],ago:30,m:6,pr:350,n:33,p:1}]}
K.forEach(function(c){c.st=c.st||[];c.n=c.st.length});
function ksave(){try{localStorage.setItem("fkr",JSON.stringify(K))}catch(e){}}
function rnd(s){var x=Math.sin(s*9301+49297)*233280;return x-Math.floor(x)}
function cart(c){
  var p=KP[c.p%6],id=c.id,d="";
  for(var i=0;i<26;i++){d+='<circle cx="'+(rnd(id+i)*300).toFixed(1)+'" cy="'+(rnd(id*3+i+7)*150).toFixed(1)+'" r="'+(1+rnd(id+i*5)*2.6).toFixed(1)+'" fill="#fff" fill-opacity="'+(.25+rnd(i+id)*.5).toFixed(2)+'"/>'}
  var fs=c.sym.length>3?38:c.sym.length>2?46:60;
  return'<svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><defs><linearGradient id="kg'+id+'" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="'+p[0]+'"/><stop offset="1" stop-color="'+p[1]+'"/></linearGradient></defs><rect width="300" height="150" fill="url(#kg'+id+')"/><circle cx="250" cy="20" r="70" fill="#fff" fill-opacity=".12"/><circle cx="30" cy="150" r="60" fill="#000" fill-opacity=".12"/>'+d+'<path d="M0 120C50 98 95 140 150 120S250 98 300 118V150H0z" fill="#fff" fill-opacity=".16"/><text x="150" y="'+(78+fs/3)+'" text-anchor="middle" font-size="'+fs+'" font-weight="800" fill="#fff" font-family="Bricolage Grotesque,system-ui,sans-serif">'+esc(c.sym)+'</text></svg>'}
function avs(c){var L="ADJMSBNK",h="";for(var i=0;i<3;i++)h+='<i style="background:'+COL[(c.p+i*2)%6]+'">'+L.charAt((c.id+i*3)%8)+'</i>';return'<div class="avs">'+h+'<b>+'+c.n+'</b></div>'}
var kq="",kgd=document.getElementById("kgd"),mk=document.getElementById("mk"),keid=null;
function krend(a){
  var L=K.filter(function(c){return(c.name+" "+c.tags.join(" ")).toLowerCase().indexOf(kq)>-1});
  kgd.innerHTML=L.length?L.map(function(c,i){
    var ago=c.ago?c.ago+" kun oldin":"Bugun";
    return'<div class="cc" data-id="'+c.id+'" style="'+(a?'animation-delay:'+(i*70)+'ms':'animation:none')+'"><div class="cv">'+cart(c)+'</div>'
     +'<div class="mw cm"><button class="dots" data-a="kmenu" data-id="'+c.id+'" aria-label="Amallar"><svg viewBox="0 0 24 24"><circle cx="12" cy="5" r="1.8"/><circle cx="12" cy="12" r="1.8"/><circle cx="12" cy="19" r="1.8"/></svg></button><div class="mn2"><button data-a="kedit" data-id="'+c.id+'">Tahrirlash</button><button class="dl" data-a="kdel" data-id="'+c.id+'">O‘chirish</button></div></div>'
     +'<div class="cb"><div class="cmeta">'+ago+' · <i></i>Faol</div><h3>'+esc(c.name)+'</h3><div class="cd"><p>'+esc(c.desc)+'</p><div class="tgs">'+c.tags.map(function(t){return'<span>'+esc(t)+'</span>'}).join("")+'</div></div></div>'
     +'<div class="cf">'+avs(c)+'<div class="bds"><span>'+c.m+'<small>oy</small></span><span>'+c.pr+'<small>ming</small></span></div></div></div>'}).join(""):'<div class="em">Kurs topilmadi</div>';
}
function kf(i){return document.getElementById("k"+i)}
function kopen(c){keid=c?c.id:null;document.getElementById("kh").textContent=c?"Kursni tahrirlash":"Yangi kurs";kf(1).value=c?c.name:"";kf(2).value=c?c.desc:"";kf(3).value=c?c.tags.join(", "):"";kf(4).value=c?c.m:3;kf(5).value=c?c.pr:400;mk.classList.add("on");setTimeout(function(){kf(1).focus()},60)}
document.getElementById("kq").addEventListener("input",function(e){kq=e.target.value.trim().toLowerCase();krend(false)});
document.getElementById("kadd").addEventListener("click",function(){kopen(null)});
document.getElementById("kc").addEventListener("click",function(){mk.classList.remove("on")});
mk.addEventListener("click",function(e){if(e.target===mk)mk.classList.remove("on")});
document.addEventListener("keydown",function(e){if(e.key==="Escape")mk.classList.remove("on")});
kgd.addEventListener("click",function(e){
  var b=e.target.closest("button[data-a]");if(!b){var cd=e.target.closest(".cc");if(cd&&!e.target.closest(".mw")){closeM();openD("k",+cd.dataset.id)}return}
  var id=+b.dataset.id,c=K.filter(function(x){return x.id===id})[0];if(!c)return;
  if(b.dataset.a==="kmenu"){var w=b.parentNode,o=w.classList.contains("on");closeM();if(!o)w.classList.add("on");return}
  closeM();
  if(b.dataset.a==="kedit"){kopen(c);return}
  if(b.dataset.a==="kdel"){K=K.filter(function(x){return x.id!==id});ksave();krend(false);tst(c.name+" o‘chirildi")}
});
document.getElementById("ks").addEventListener("click",function(){
  var nm=kf(1).value.trim();if(!nm){kf(1).focus();return}
  var tg=kf(3).value.split(",").map(function(t){return t.trim()}).filter(Boolean).slice(0,3);
  var o={name:nm,desc:kf(2).value.trim()||"Kurs tavsifi tez orada qo‘shiladi.",tags:tg.length?tg:["Kurs"],m:Math.max(1,parseInt(kf(4).value,10)||3),pr:Math.max(0,parseInt(kf(5).value,10)||0)};
  if(keid){var c=K.filter(function(x){return x.id===keid})[0];if(c)for(var k in o)c[k]=o[k];ksave();mk.classList.remove("on");krend(false);tst("Kurs yangilandi");return}
  o.id=Date.now();o.ago=0;o.n=0;o.p=K.length;o.sym=nm.charAt(0).toUpperCase()+nm.charAt(1).toLowerCase();K.push(o);
  ksave();mk.classList.remove("on");kq="";document.getElementById("kq").value="";krend(true);tst("Yangi kurs qo‘shildi");
});
function theme(n){n=n.toLowerCase();
  if(/python|piton/.test(n))return"py";
  if(/web|html|front|sayt|react|javascript/.test(n))return"web";
  if(/matem|algebra|geometr|fizika/.test(n))return"mat";
  if(/smm|marketing|reklama|target/.test(n))return"smm";
  if(/dizayn|design|grafik|figma/.test(n))return"dz";
  if(/rus/.test(n))return"ru";
  if(/ingliz|ielts|english|til/.test(n))return"en";
  return"bk"}
var FF=' font-family="Bricolage Grotesque,system-ui,sans-serif"';
function scene(t,p){
  if(t==="en")return'<rect x="56" y="26" width="112" height="50" rx="16" fill="#fff"/><path d="M80 76l-6 16 22-16z" fill="#fff"/><text x="112" y="59" text-anchor="middle" font-size="24" font-weight="800" fill="'+p[0]+'"'+FF+'>Hello!</text><rect x="132" y="84" width="104" height="42" rx="15" fill="#fff" fill-opacity=".88"/><path d="M216 126l8 14-22-14z" fill="#fff" fill-opacity=".88"/><text x="184" y="113" text-anchor="middle" font-size="20" font-weight="800" fill="'+p[1]+'"'+FF+'>Salom</text><circle cx="240" cy="42" r="26" fill="#fff" fill-opacity=".95"/><text x="240" y="50" text-anchor="middle" font-size="22" font-weight="800" fill="'+p[0]+'"'+FF+'>7.5</text>';
  if(t==="web")return'<rect x="48" y="22" width="204" height="108" rx="12" fill="#fff" fill-opacity=".96"/><rect x="48" y="22" width="204" height="22" rx="12" fill="#e8ecf3"/><rect x="48" y="34" width="204" height="10" fill="#e8ecf3"/><circle cx="62" cy="33" r="4" fill="#ff5f57"/><circle cx="75" cy="33" r="4" fill="#febc2e"/><circle cx="88" cy="33" r="4" fill="#28c840"/><rect x="62" y="56" width="70" height="8" rx="4" fill="'+p[0]+'"/><rect x="74" y="72" width="110" height="8" rx="4" fill="#10a37f"/><rect x="74" y="88" width="84" height="8" rx="4" fill="#f0a42c"/><rect x="62" y="104" width="50" height="8" rx="4" fill="'+p[1]+'"/><rect x="120" y="104" width="64" height="8" rx="4" fill="#cbd5e1"/><text x="234" y="118" text-anchor="end" font-size="20" font-weight="800" fill="'+p[0]+'" fill-opacity=".55"'+FF+'>&lt;/&gt;</text>';
  if(t==="mat")return'<g stroke="#fff" stroke-opacity=".18" stroke-width="1"><path d="M0 37.5H300M0 75H300M0 112.5H300M75 0V150M150 0V150M225 0V150"/></g><path d="M200 128V60L262 128z" fill="none" stroke="#fff" stroke-width="3" stroke-opacity=".8" stroke-linejoin="round"/><text x="46" y="104" font-size="64" font-weight="800" fill="#fff"'+FF+'>\u2211</text><text x="128" y="78" font-size="50" font-weight="800" fill="#fff" fill-opacity=".85"'+FF+'>\u03c0</text><text x="112" y="128" font-size="26" font-weight="800" fill="#fff" fill-opacity=".7"'+FF+'>x\u00b2+y\u00b2</text><text x="236" y="52" font-size="34" font-weight="800" fill="#fff" fill-opacity=".8"'+FF+'>\u221a</text>';
  if(t==="py")return'<rect x="44" y="20" width="212" height="110" rx="12" fill="#0f172a" fill-opacity=".93"/><circle cx="58" cy="34" r="4" fill="#ff5f57"/><circle cx="71" cy="34" r="4" fill="#febc2e"/><circle cx="84" cy="34" r="4" fill="#28c840"/><g font-family="ui-monospace,Menlo,Consolas,monospace" font-size="14" font-weight="700"><text x="58" y="68"><tspan fill="#f472b6">def</tspan><tspan fill="#60a5fa"> salom</tspan><tspan fill="#e2e8f0">():</tspan></text><text x="74" y="90"><tspan fill="#34d399">print</tspan><tspan fill="#fbbf24">("Py")</tspan></text><text x="58" y="114"><tspan fill="#94a3b8">&gt;&gt;&gt; </tspan><tspan fill="#e2e8f0">salom()</tspan></text></g>';
  if(t==="smm")return'<rect x="40" y="82" width="20" height="44" rx="4" fill="#fff" fill-opacity=".55"/><rect x="68" y="66" width="20" height="60" rx="4" fill="#fff" fill-opacity=".7"/><rect x="96" y="48" width="20" height="78" rx="4" fill="#fff" fill-opacity=".85"/><rect x="124" y="30" width="20" height="96" rx="4" fill="#fff"/><path d="M178 70l54-26v76l-54-26z" fill="#fff"/><rect x="164" y="66" width="20" height="28" rx="5" fill="#fff" fill-opacity=".9"/><path d="M186 96l8 26h14l-8-24z" fill="#fff" fill-opacity=".8"/><path d="M244 62c8 8 8 24 0 32M254 52c14 14 14 44 0 58" fill="none" stroke="#fff" stroke-width="4" stroke-linecap="round" stroke-opacity=".85"/><path d="M200 46l-14-12c-12-12 6-24 14-10c8-14 26-2 14 10z" fill="#fff" fill-opacity=".92"/>';
  if(t==="ru")return'<text x="26" y="62" font-size="64" font-weight="800" fill="#fff" fill-opacity=".28"'+FF+'>\u042f</text><text x="232" y="64" font-size="58" font-weight="800" fill="#fff" fill-opacity=".28"'+FF+'>\u0416</text><text x="38" y="136" font-size="52" font-weight="800" fill="#fff" fill-opacity=".22"'+FF+'>\u0414</text><text x="222" y="138" font-size="48" font-weight="800" fill="#fff" fill-opacity=".22"'+FF+'>\u0428</text><rect x="74" y="40" width="152" height="58" rx="20" fill="#fff"/><path d="M108 98l-8 20 28-20z" fill="#fff"/><text x="150" y="78" text-anchor="middle" font-size="26" font-weight="800" fill="'+p[0]+'"'+FF+'>\u041f\u0440\u0438\u0432\u0435\u0442!</text>';
  if(t==="dz")return'<path d="M104 28c-32 0-52 22-52 48s20 46 46 46c10 0 14-6 10-14-4-8 0-14 10-14h18c20 0 34-14 34-32 0-24-28-34-66-34z" fill="#fff" fill-opacity=".96"/><circle cx="84" cy="62" r="9" fill="#e5484d"/><circle cx="110" cy="50" r="9" fill="#f0a42c"/><circle cx="138" cy="58" r="9" fill="#10a37f"/><circle cx="76" cy="90" r="9" fill="#3b5bff"/><g transform="rotate(35 220 72)"><rect x="208" y="14" width="24" height="86" rx="5" fill="#fff"/><rect x="208" y="14" width="24" height="16" rx="5" fill="#e5484d"/><path d="M208 100h24l-12 24z" fill="#f0a42c"/><path d="M215 112h10l-5 12z" fill="#334155"/></g>';
  return'<path d="M150 50C128 38 96 38 66 48v64c30-10 62-10 84 4z" fill="#fff" fill-opacity=".96"/><path d="M150 50c22-12 54-12 84-2v64c-30-10-62-10-84 4z" fill="#fff" fill-opacity=".8"/><path d="M150 50v66" stroke="'+p[0]+'" stroke-width="3"/><path d="M110 28l40-16 40 16-40 16z" fill="#fff"/>';
}
function cart(c){
  var p=KP[c.p%6],id=c.id,d="",t=theme(c.name);
  for(var i=0;i<16;i++){d+='<circle cx="'+(rnd(id+i)*300).toFixed(1)+'" cy="'+(rnd(id*3+i+7)*150).toFixed(1)+'" r="'+(1+rnd(id+i*5)*2.4).toFixed(1)+'" fill="#fff" fill-opacity="'+(.2+rnd(i+id)*.4).toFixed(2)+'"/>'}
  return'<svg viewBox="0 0 300 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><defs><linearGradient id="kg'+id+'" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="'+p[0]+'"/><stop offset="1" stop-color="'+p[1]+'"/></linearGradient></defs><rect width="300" height="150" fill="url(#kg'+id+')"/><circle cx="262" cy="14" r="70" fill="#fff" fill-opacity=".12"/><circle cx="24" cy="150" r="60" fill="#000" fill-opacity=".12"/>'+d+'<path d="M0 124C50 102 95 144 150 124S250 102 300 122V150H0z" fill="#fff" fill-opacity=".14"/>'+scene(t,p)+'</svg>'}
try{if(app.classList.contains("v-k"))krend(false)}catch(e){}
function cnt(){var n=np.querySelectorAll("li.u").length,u=[];bc.textContent=n;bc.classList.toggle("z",!n);np.querySelectorAll("li").forEach(function(l,i){if(l.classList.contains("u"))u.push(i)});try{localStorage.setItem("fnt",JSON.stringify(u))}catch(e){}}
(function(){var s=null;try{s=JSON.parse(localStorage.getItem("fnt"))}catch(e){}if(Array.isArray(s))np.querySelectorAll("li").forEach(function(l,i){l.classList.toggle("u",s.indexOf(i)>-1)});cnt()})();
var _v=view;view=function(v){_v(v);try{localStorage.setItem("fv",v)}catch(e){}};
document.getElementById("pr").addEventListener("click",function(){try{window.print()}catch(e){tst("Chop etish uchun Ctrl+P bosing")}});
(function(){var sv=null;try{sv=localStorage.getItem("fv")}catch(e){}if(sv==="g"||sv==="k")_v(sv)})();
function srcHtml(){
  var c=document.documentElement.cloneNode(true);
  ["#gg","#kgd","#tb","#fn","#mo","#gch","#mg"].forEach(function(s){var e=c.querySelector(s);if(e)e.innerHTML=""});
  c.querySelectorAll(".dot").forEach(function(e){e.remove()});
  var ts2=c.querySelector("#toast");if(ts2){ts2.className="toast";ts2.textContent=""}
  var ln=c.querySelector("#line");if(ln)ln.setAttribute("style","transition:stroke-dashoffset 2s ease");
  var ar=c.querySelector("#area");if(ar)ar.setAttribute("style","opacity:0;transition:opacity 1s 1.2s");
  c.removeAttribute("data-theme");
  c.querySelectorAll(".md,.np").forEach(function(e){e.classList.remove("on")});
  var ap=c.querySelector(".app");if(ap)ap.className="app";
  c.querySelectorAll(".k,.p").forEach(function(e){e.removeAttribute("style")});
  return"<!DOCTYPE html>\n"+c.outerHTML}
function oldCopy(t){var a=document.createElement("textarea");a.value=t;a.style.cssText="position:fixed;opacity:0";document.body.appendChild(a);a.select();var ok=false;try{ok=document.execCommand("copy")}catch(e){}a.remove();return ok}
function copyTxt(t){
  if(navigator.clipboard&&navigator.clipboard.writeText){return navigator.clipboard.writeText(t).then(function(){return true},function(){return oldCopy(t)})}
  return Promise.resolve(oldCopy(t))}
document.getElementById("cp").addEventListener("click",function(){
  var t=srcHtml();
  copyTxt(t).then(function(ok){tst(ok?"Kod nusxalandi ("+Math.round(t.length/1024)+" KB)":"Nusxalab bo‘lmadi, brauzer ruxsat bermadi")});
});
function avs(c){var n=(c.st||[]).length;if(!n)return'<div class="avs"><b style="margin-left:0">Hali o‘quvchi yo‘q</b></div>';var h="";c.st.slice(0,3).forEach(function(s,i){h+='<i style="background:'+COL[(c.p+i*2)%6]+'">'+esc(s.name.charAt(0).toUpperCase())+'</i>'});return'<div class="avs">'+h+'<b>'+n+' o‘quvchi</b></div>'}
var dm=document.getElementById("dm"),dk=null,dobj=null,d1=document.getElementById("d1"),d2=document.getElementById("d2"),dab=document.getElementById("da");
function openD(k,id){
  var o=(k==="g"?G:K).filter(function(x){return x.id===id})[0];if(!o)return;
  dk=k;dobj=o;o.st=o.st||[];
  document.getElementById("dt").textContent=o.name;
  document.getElementById("ds").textContent=k==="g"?o.course+" · "+o.teacher+" · "+(o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" · "+o.time:o.desc;
  d1.value="";d2.value="";dm.classList.add("on");drender();
  setTimeout(function(){if(!d1.disabled)d1.focus()},80);
}
function drender(){
  var o=dobj,n=o.st.length,g=dk==="g",full=g&&n>=o.cap;
  o.n=n;
  document.getElementById("dc").innerHTML='<div class="dcr"><span><b>'+n+'</b>'+(g?' / '+o.cap:'')+' o‘quvchi</span>'+(full?'<span class="tag o">Guruh to‘lgan</span>':'')+'</div>'+(g?'<div class="bar"><i style="width:'+Math.min(100,n/o.cap*100)+'%"></i></div>':'');
  document.getElementById("dl").innerHTML=n?o.st.map(function(s,i){return'<li><i style="background:'+COL[i%6]+'">'+esc(s.name.charAt(0).toUpperCase())+'</i><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"")+'</span><button class="sdel" data-i="'+i+'" aria-label="O‘chirish" title="O‘chirish">×</button></li>'}).join(""):'<li class="dem">Hozircha o‘quvchi qo‘shilmagan</li>';
  d1.disabled=d2.disabled=dab.disabled=full;document.getElementById("dopen").disabled=full;dab.textContent="Saqlash";
  var L=document.getElementById("dl");L.scrollTop=L.scrollHeight;
}
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  var o=dobj;if(dk==="g"&&o.st.length>=o.cap){tst("Guruh to‘lgan");return}
  o.st.push({name:nm,phone:d2.value.trim()});o.n=o.st.length;
  d1.value="";d2.value="";
  if(dk==="g"){gsave();rend(false)}else{ksave();krend(false)}
  drender();if(!d1.disabled)d1.focus();tst(nm+" qo‘shildi");
}
dab.addEventListener("click",dadd);
[d1,d2].forEach(function(i){i.addEventListener("keydown",function(e){if(e.key==="Enter")dadd()})});
document.getElementById("dx").addEventListener("click",function(){dm.classList.remove("on")});
dm.addEventListener("click",function(e){if(e.target===dm)dm.classList.remove("on")});
document.addEventListener("keydown",function(e){if(e.key==="Escape")dm.classList.remove("on")});
try{if(app.classList.contains("v-g"))rend(false);if(app.classList.contains("v-k"))krend(false)}catch(e){}
document.getElementById("dl").addEventListener("click",function(e){
  var b=e.target.closest(".sdel");if(!b||!dobj)return;
  var o=dobj,i=+b.dataset.i,s=o.st[i];if(!s)return;
  o.st.splice(i,1);o.n=o.st.length;
  if(dk==="g"){gsave();rend(false)}else{ksave();krend(false)}
  drender();tst(s.name+" o‘chirildi");
});
var fsb=document.getElementById("fs2"),IE='<path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/>',IC='<path d="M9 4v5H4M15 4v5h5M9 20v-5H4M15 20v-5h5"/>';
function fsOn(){return!!(document.fullscreenElement||document.webkitFullscreenElement)}
function fsToggle(){
  var el=document.documentElement;
  try{
    if(fsOn()){(document.exitFullscreen||document.webkitExitFullscreen).call(document)}
    else{var r=(el.requestFullscreen||el.webkitRequestFullscreen).call(el);if(r&&r.catch)r.catch(function(){tst("To‘liq ekranga ruxsat berilmadi. F11 tugmasini bosing")})}
  }catch(e){tst("To‘liq ekran uchun F11 tugmasini bosing")}
}
function fsSync(){var on=fsOn();fsb.firstElementChild.innerHTML=on?IC:IE;fsb.title=on?"To‘liq ekrandan chiqish (F)":"To‘liq ekran (F)"}



var dopen=document.getElementById("dopen"),dform=document.getElementById("dform");
function dreset(){dform.classList.remove("on");dopen.textContent="+ O‘quvchi qo‘shish"}
dopen.addEventListener("click",function(){var o=dform.classList.toggle("on");dopen.textContent=o?"Bekor qilish":"+ O‘quvchi qo‘shish";if(o)setTimeout(function(){d1.focus()},60)});
var _od=openD;openD=function(k,id){dreset();_od(k,id)};
function av(i){return document.getElementById("a"+i)}
function dclear(){d1.value="";d2.value="";[2,4,5,7].forEach(function(i){av(i).value=""});av(6).value="paid"}
function drender(){
  var o=dobj,n=o.st.length,g=dk==="g",full=g&&n>=o.cap;o.n=n;
  document.getElementById("dc").innerHTML='<div class="dcr"><span><b>'+n+'</b>'+(g?' / '+o.cap:'')+' o‘quvchi</span>'+(full?'<span class="tag o">Guruh to‘lgan</span>':'')+'</div>'+(g?'<div class="bar"><i style="width:'+Math.min(100,n/o.cap*100)+'%"></i></div>':'');
  var PY={paid:["To‘langan","w"],part:["Qisman","o"],debt:["Qarzdor","r"]};
  document.getElementById("dl").innerHTML=n?o.st.map(function(s,i){
    var p=PY[s.pay],sub=[s.phone,s.age?s.age+" yosh":"",s.parent?"Ota-ona: "+s.parent:""].filter(Boolean).join(" · ");
    return'<li><i style="background:'+COL[i%6]+'">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sd"><b>'+esc(s.name)+'</b>'+(sub?'<span>'+esc(sub)+'</span>':'')+(s.note?'<em>'+esc(s.note)+'</em>':'')+'</div>'+(p?'<span class="tag '+p[1]+'">'+ptx(s,p)+'</span>':'')+'<button class="sdel" data-i="'+i+'" aria-label="O‘chirish" title="O‘chirish">×</button></li>'}).join(""):'<li class="dem">Hozircha o‘quvchi qo‘shilmagan</li>';
  d1.disabled=d2.disabled=dab.disabled=full;document.getElementById("dopen").disabled=full;dab.textContent="Saqlash";
  var L=document.getElementById("dl");L.scrollTop=L.scrollHeight;
}
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  var o=dobj;if(!o)return;
  if(dk==="g"&&o.st.length>=o.cap){tst("Guruh to‘lgan");return}
  var ln=av(2).value.trim();
  o.st.push({name:nm+(ln?" "+ln:""),phone:d2.value.trim(),parent:av(4).value.trim(),age:av(5).value.trim(),pay:av(6).value,note:av(7).value.trim()});
  o.n=o.st.length;
  if(dk==="g"){gsave();rend(false)}else{ksave();krend(false)}
  dreset();drender();tst(nm+" qo‘shildi");
}
dopen.addEventListener("click",function(){if(dform.classList.contains("on")){dclear();document.getElementById("ags").textContent=dobj?dobj.name:""}});
dform.addEventListener("click",function(e){if(e.target===dform)dreset()});
document.getElementById("ac").addEventListener("click",dreset);
[2,4,5,7].forEach(function(i){av(i).addEventListener("keydown",function(e){if(e.key==="Enter")dadd()})});
document.addEventListener("keydown",function(e){if(e.key==="Escape"&&dform.classList.contains("on")){dreset();e.stopImmediatePropagation()}},true);
var sMode=false,sf="all",sq="",sch=document.getElementById("sch"),sgd=document.getElementById("sgd"),PY2={paid:["To‘langan","w"],part:["Qisman","o"],debt:["Qarzdor","r"]};
function dreset(){dform.classList.remove("on");dopen.textContent="+ O‘quvchi qo‘shish";sMode=false;document.getElementById("a8w").style.display="none"}
function sall(){var A=[];G.forEach(function(g){(g.st||[]).forEach(function(s,i){A.push({s:s,k:"g",o:g,i:i})})});K.forEach(function(c){(c.st||[]).forEach(function(s,i){A.push({s:s,k:"k",o:c,i:i})})});return A}
function srend(a){
  var A=sall(),cn={all:A.length,paid:0,part:0,debt:0};A.forEach(function(x){if(cn[x.s.pay]!==undefined)cn[x.s.pay]++});
  sch.innerHTML=[["all","Hammasi"],["paid","To‘langan"],["part","Qisman"],["debt","Qarzdor"]].map(function(c){return'<button class="ch'+(sf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
  var L=A.filter(function(x){return(sf==="all"||x.s.pay===sf)&&(x.s.name+" "+(x.s.phone||"")+" "+x.o.name).toLowerCase().indexOf(sq)>-1});
  sgd.innerHTML=L.length?L.map(function(x,i){
    var s=x.s,p=PY2[s.pay],sub=[s.age?s.age+" yosh":"",s.parent?"Ota-ona: "+s.parent:""].filter(Boolean).join(" · ");
    return'<div class="sc" data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';'+(a?'animation-delay:'+Math.min(i,12)*50+'ms':'animation:none')+'"><div class="sh"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div>'
     +'</div>'
     +'<div class="sm"><div class="src"><span class="tag'+(x.k==="k"?" o":"")+'">'+(x.k==="g"?"Guruh":"Kurs")+'</span><span>'+esc(x.o.name)+'</span></div>'+(p?'<span class="tag '+p[1]+'">'+ptx(s,p)+'</span>':'')+'</div>'
     +'<div class="sm2">'+esc(sub||"Qo‘shimcha ma’lumot yo‘q")+'</div>'+(s.note?'<div class="sm2">'+esc(s.note)+'</div>':'')+'</div>'}).join(""):'<div class="em">'+(A.length?"O‘quvchi topilmadi":"Hozircha o‘quvchi yo‘q. Tepadagi tugma orqali qo‘shing")+'</div>';
}
var _v2=view;
view=function(v){
  if(v==="s"){
    app.classList.remove("v-g","v-k");app.classList.add("v-s");
    document.querySelectorAll(".nv[data-v]").forEach(function(b){b.classList.toggle("on",b.dataset.v==="s")});
    tt.textContent="O‘quvchilar";ts.textContent="Ferdinant CRM · barcha o‘quvchilar";srend(true);
    try{localStorage.setItem("fv","s")}catch(e){}return}
  app.classList.remove("v-s");_v2(v)};
sch.addEventListener("click",function(e){var b=e.target.closest(".ch");if(b){sf=b.dataset.f;srend(true)}});
document.getElementById("sq").addEventListener("input",function(e){sq=e.target.value.trim().toLowerCase();srend(false)});
sgd.addEventListener("click",function(e){
  var b=e.target.closest("button[data-a]");if(!b){var sc=e.target.closest(".sc");if(sc&&!e.target.closest(".mw")){closeM();sdOpen(sc.dataset.k,+sc.dataset.id,+sc.dataset.i)}return}
  if(b.dataset.a==="smenu"){var w=b.parentNode,o=w.classList.contains("on");closeM();if(!o)w.classList.add("on");return}
  closeM();
  if(b.dataset.a==="sedit"){sEditOpen(b.dataset.k,+b.dataset.id,+b.dataset.i);return}
  if(b.dataset.a==="sdel"){
    var ow=(b.dataset.k==="g"?G:K).filter(function(x){return x.id===+b.dataset.id})[0];if(!ow)return;
    var s=ow.st.splice(+b.dataset.i,1)[0];ow.n=ow.st.length;
    if(b.dataset.k==="g")gsave();else ksave();
    srend(false);tst((s?s.name:"O‘quvchi")+" o‘chirildi");
  }
});
document.getElementById("sadd").addEventListener("click",function(){
  var opts="";
  if(G.length)opts+='<optgroup label="Guruhlar">'+G.map(function(g){return'<option value="g:'+g.id+'">'+esc(g.name)+((g.st||[]).length>=g.cap?" (to‘lgan)":"")+'</option>'}).join("")+'</optgroup>';
  if(K.length)opts+='<optgroup label="Kurslar">'+K.map(function(c){return'<option value="k:'+c.id+'">'+esc(c.name)+'</option>'}).join("")+'</optgroup>';
  if(!opts){tst("Avval guruh yoki kurs qo‘shing");return}
  sMode=true;av(8).innerHTML=opts;document.getElementById("a8w").style.display="grid";
  d1.disabled=d2.disabled=dab.disabled=false;dclear();
  document.getElementById("ags").textContent="Guruh yoki kursni tanlang";
  dform.classList.add("on");setTimeout(function(){d1.focus()},60);
});
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  if(sMode){var pv=av(8).value.split(":");dk=pv[0];dobj=(dk==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0]}
  var o=dobj;if(!o)return;o.st=o.st||[];
  if(dk==="g"&&o.st.length>=o.cap){tst("Guruh to‘lgan");return}
  var ln=av(2).value.trim();
  o.st.push({name:nm+(ln?" "+ln:""),phone:d2.value.trim(),parent:av(4).value.trim(),age:av(5).value.trim(),pay:av(6).value,note:av(7).value.trim()});
  o.n=o.st.length;
  if(dk==="g")gsave();else ksave();
  var was=sMode;
  if(was)srend(false);else{if(dk==="g")rend(false);else krend(false);drender()}
  dreset();tst(nm+" qo‘shildi");
}
(function(){var sv=null;try{sv=localStorage.getItem("fv")}catch(e){}if(sv==="s")view("s")})();
var sCur=null,sEdit=null,sdConf=false,sdm=document.getElementById("sdm");
function dreset(){dform.classList.remove("on");dopen.textContent="+ O‘quvchi qo‘shish";sMode=false;sEdit=null;document.getElementById("a8w").style.display="none";document.getElementById("ah3").textContent="Yangi o‘quvchi"}
function sOpts(){var h="";
  if(G.length)h+='<optgroup label="Guruhlar">'+G.map(function(g){return'<option value="g:'+g.id+'">'+esc(g.name)+'</option>'}).join("")+'</optgroup>';
  if(K.length)h+='<optgroup label="Kurslar">'+K.map(function(c){return'<option value="k:'+c.id+'">'+esc(c.name)+'</option>'}).join("")+'</optgroup>';return h}
function sref(k,id,i){var o=(k==="g"?G:K).filter(function(x){return x.id===id})[0];return o&&o.st&&o.st[i]?{k:k,o:o,i:i,s:o.st[i]}:null}
function sdClose(){sdm.classList.remove("on");sCur=null;sdConf=false;document.getElementById("sddl").textContent="O‘chirish"}
function sdOpen(k,id,i){
  var r=sref(k,id,i);if(!r)return;sCur=r;sdConf=false;
  var s=r.s,o=r.o,p=PY2[s.pay],av2=document.getElementById("sdav");
  av2.textContent=s.name.charAt(0).toUpperCase();av2.style.setProperty("--t",COL[(s.name.charCodeAt(0)||0)%6]);
  document.getElementById("sdn").textContent=s.name;document.getElementById("sdp").textContent=s.phone||"Telefon kiritilmagan";
  var R=[["Telefon",s.phone||"—"],["Ota-ona telefoni",s.parent||"—"],["Yoshi",s.age?s.age+" yosh":"—"],["To‘lov holati",p?'<span class="tag '+p[1]+'">'+p[0]+'</span>':"—",1],[k==="g"?"Guruh":"Kurs",o.name]];
  if(k==="g")R.push(["O‘qituvchi",o.teacher],["Dars vaqti",(o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" · "+o.time]);
  else R.push(["Davomiyligi",o.m+" oy"],["Narxi",o.pr+" ming so‘m"]);
  R.push(["Izoh",s.note||"—"]);
  document.getElementById("sdg").innerHTML=R.map(function(x){return'<div class="sdi"><small>'+x[0]+'</small><b>'+(x[2]?x[1]:esc(x[1]))+'</b></div>'}).join("");
  document.getElementById("sddl").textContent="O‘chirish";sdm.classList.add("on");
}
function sEditOpen(k,id,i){
  var r=sref(k,id,i);if(!r)return;sEdit=r;sMode=false;
  var s=r.s,pt=s.name.split(" "),first=pt.shift();
  av(8).innerHTML=sOpts();av(8).value=k+":"+id;
  d1.disabled=d2.disabled=dab.disabled=false;
  d1.value=first;av(2).value=pt.join(" ");d2.value=s.phone||"";av(4).value=s.parent||"";av(5).value=s.age||"";av(6).value=s.pay||"paid";av(7).value=s.note||"";
  document.getElementById("a8w").style.display="grid";
  document.getElementById("ah3").textContent="O‘quvchini tahrirlash";document.getElementById("ags").textContent=s.name;
  dform.classList.add("on");setTimeout(function(){d1.focus()},60);
}
document.getElementById("sdx").addEventListener("click",sdClose);
sdm.addEventListener("click",function(e){if(e.target===sdm)sdClose()});
document.addEventListener("keydown",function(e){if(e.key==="Escape"&&sdm.classList.contains("on"))sdClose()});
document.getElementById("sded").addEventListener("click",function(){var r=sCur;if(!r)return;sdClose();sEditOpen(r.k,r.o.id,r.i)});
document.getElementById("sddl").addEventListener("click",function(){
  if(!sCur)return;
  if(!sdConf){sdConf=true;this.textContent="Aniq o‘chiraymi?";return}
  var r=sCur;r.o.st.splice(r.i,1);r.o.n=r.o.st.length;if(r.k==="g")gsave();else ksave();
  sdClose();srend(false);tst(r.s.name+" o‘chirildi");
});
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  var ln=av(2).value.trim(),full=nm+(ln?" "+ln:"");
  var data={name:full,phone:d2.value.trim(),parent:av(4).value.trim(),age:av(5).value.trim(),pay:av(6).value,note:av(7).value.trim()};
  if(sEdit){
    var r=sEdit,s=r.o.st[r.i];if(!s){dreset();return}
    var pv=av(8).value.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0]||r.o;
    if(o2!==r.o){
      if(pv[0]==="g"&&(o2.st||[]).length>=o2.cap){tst("Guruh to‘lgan");return}
      r.o.st.splice(r.i,1);r.o.n=r.o.st.length;o2.st=o2.st||[];o2.st.push(data);o2.n=o2.st.length;
    }else{for(var q in data)s[q]=data[q]}
    gsave();ksave();dreset();srend(false);tst(full+" yangilandi");return;
  }
  if(sMode){var p2=av(8).value.split(":");dk=p2[0];dobj=(dk==="g"?G:K).filter(function(x){return x.id===+p2[1]})[0]}
  var o=dobj;if(!o)return;o.st=o.st||[];
  if(dk==="g"&&o.st.length>=o.cap){tst("Guruh to‘lgan");return}
  o.st.push(data);o.n=o.st.length;
  if(dk==="g")gsave();else ksave();
  var was=sMode;
  if(was)srend(false);else{if(dk==="g")rend(false);else krend(false);drender()}
  dreset();tst(nm+" qo‘shildi");
}
function ptx(s,p){return s.paid>0?s.paid+" ming":p[0]}
function pst(a,pr){a=+a||0;if(a<=0)return"debt";if(pr&&a<pr)return"part";return"paid"}
function price(o,k){
  if(k==="k")return o.pr||0;
  var c=(o.course||"").toLowerCase(),m=K.filter(function(x){var n=x.name.toLowerCase();return c.indexOf(n.slice(0,4))>-1||n.indexOf(c.slice(0,4))>-1})[0];
  return m?m.pr:0}
function dclear(){d1.value="";d2.value="";[2,4,5,6,7].forEach(function(i){av(i).value=""})}
function sEditOpen(k,id,i){
  var r=sref(k,id,i);if(!r)return;sEdit=r;sMode=false;
  var s=r.s,pt=s.name.split(" "),first=pt.shift();
  av(8).innerHTML=sOpts();av(8).value=k+":"+id;
  d1.disabled=d2.disabled=dab.disabled=false;
  d1.value=first;av(2).value=pt.join(" ");d2.value=s.phone||"";av(4).value=s.parent||"";av(5).value=s.age||"";av(6).value=s.paid!==undefined?s.paid:"";av(7).value=s.note||"";
  document.getElementById("a8w").style.display="grid";
  document.getElementById("ah3").textContent="O‘quvchini tahrirlash";document.getElementById("ags").textContent=s.name;
  dform.classList.add("on");setTimeout(function(){d1.focus()},60);
}
function sdOpen(k,id,i){
  var r=sref(k,id,i);if(!r)return;sCur=r;sdConf=false;
  var s=r.s,o=r.o,p=PY2[s.pay],av2=document.getElementById("sdav");
  av2.textContent=s.name.charAt(0).toUpperCase();av2.style.setProperty("--t",COL[(s.name.charCodeAt(0)||0)%6]);
  document.getElementById("sdn").textContent=s.name;document.getElementById("sdp").textContent=s.phone||"Telefon kiritilmagan";
  var pay=(s.paid>0?esc(String(s.paid))+" ming so‘m ":"")+(p?'<span class="tag '+p[1]+'">'+p[0]+'</span>':"");
  var R=[["Telefon",s.phone||"—"],["Ota-ona telefoni",s.parent||"—"],["Yoshi",s.age?s.age+" yosh":"—"],["To‘lov",pay||"—",1],[k==="g"?"Guruh":"Kurs",o.name]];
  if(k==="g")R.push(["O‘qituvchi",o.teacher],["Dars vaqti",(o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" · "+o.time]);
  else R.push(["Davomiyligi",o.m+" oy"],["Kurs narxi",o.pr+" ming so‘m"]);
  R.push(["Izoh",s.note||"—"]);
  document.getElementById("sdg").innerHTML=R.map(function(x){return'<div class="sdi"><small>'+x[0]+'</small><b>'+(x[2]?x[1]:esc(x[1]))+'</b></div>'}).join("");
  document.getElementById("sddl").textContent="O‘chirish";sdm.classList.add("on");
}
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  var ln=av(2).value.trim(),full=nm+(ln?" "+ln:""),amt=av(6).value.trim();
  var data={name:full,phone:d2.value.trim(),parent:av(4).value.trim(),age:av(5).value.trim(),note:av(7).value.trim(),paid:amt===""?0:Math.max(0,+amt||0)};
  if(sEdit){
    var r=sEdit,s=r.o.st[r.i];if(!s){dreset();return}
    var pv=av(8).value.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0]||r.o;
    if(amt===""&&s.paid===undefined){delete data.paid;data.pay=s.pay||"debt"}else data.pay=pst(data.paid,price(o2,pv[0]));
    if(o2!==r.o){
      if(pv[0]==="g"&&(o2.st||[]).length>=o2.cap){tst("Guruh to‘lgan");return}
      r.o.st.splice(r.i,1);r.o.n=r.o.st.length;o2.st=o2.st||[];o2.st.push(data);o2.n=o2.st.length;
    }else{for(var q in data)s[q]=data[q]}
    gsave();ksave();dreset();srend(false);tst(full+" yangilandi");return;
  }
  if(sMode){var p2=av(8).value.split(":");dk=p2[0];dobj=(dk==="g"?G:K).filter(function(x){return x.id===+p2[1]})[0]}
  var o=dobj;if(!o)return;o.st=o.st||[];
  if(dk==="g"&&o.st.length>=o.cap){tst("Guruh to‘lgan");return}
  data.pay=pst(data.paid,price(o,dk));
  o.st.push(data);o.n=o.st.length;
  if(dk==="g")gsave();else ksave();
  var was=sMode;
  if(was)srend(false);else{if(dk==="g")rend(false);else krend(false);drender()}
  dreset();tst(nm+" qo‘shildi");
}
var sp=1,PS=12,skp="",spg=document.getElementById("spg");
function debtOf(x){var pr=price(x.o,x.k),s=x.s;
  if(s.paid!==undefined&&s.paid!=="")return Math.max(0,pr-(+s.paid||0));
  if(s.pay==="paid")return 0;if(s.pay==="debt")return pr;return null}
function pnum(N){if(N<=7){var a=[];for(var i=1;i<=N;i++)a.push(i);return a}
  var set={1:1};set[N]=1;set[sp-1]=1;set[sp]=1;set[sp+1]=1;
  var ks=Object.keys(set).map(Number).filter(function(n){return n>=1&&n<=N}).sort(function(a,b){return a-b}),o=[];
  ks.forEach(function(n,i){if(i&&n-ks[i-1]>1)o.push("\u2026");o.push(n)});return o}
function srend(a){
  var A=sall(),cn={all:A.length,paid:0,part:0,debt:0};A.forEach(function(x){if(cn[x.s.pay]!==undefined)cn[x.s.pay]++});
  sch.innerHTML=[["all","Hammasi"],["paid","To‘langan"],["part","Qisman"],["debt","Qarzdor"]].map(function(c){return'<button class="ch'+(sf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
  var L=A.filter(function(x){return(sf==="all"||x.s.pay===sf)&&(x.s.name+" "+(x.s.phone||"")+" "+x.o.name).toLowerCase().indexOf(sq)>-1});
  var key=sf+"|"+sq;if(key!==skp){sp=1;skp=key}
  var pages=Math.max(1,Math.ceil(L.length/PS));if(sp>pages)sp=pages;if(sp<1)sp=1;
  var from=(sp-1)*PS,P=L.slice(from,from+PS);
  sgd.innerHTML=P.length?P.map(function(x,i){
    var s=x.s,p=PY2[s.pay],d=debtOf(x),sub=[s.age?s.age+" yosh":"",s.parent?"Ota-ona: "+s.parent:""].filter(Boolean).join(" · ");
    return'<div class="sc" data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';'+(a?'animation-delay:'+Math.min(i,12)*45+'ms':'animation:none')+'"><div class="sh"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div></div>'
     +'<div class="sm"><div class="src"><span class="tag'+(x.k==="k"?" o":"")+'">'+(x.k==="g"?"Guruh":"Kurs")+'</span><span>'+esc(x.o.name)+'</span></div>'+(p?'<span class="tag '+p[1]+'">'+ptx(s,p)+'</span>':'')+'</div>'
     +'<div class="sm2">'+esc(sub||"Qo‘shimcha ma’lumot yo‘q")+'</div>'
     +'<div class="sm3 '+(d===null?"nu":d>0?"dn":"ok")+'">'+(d===null?"Qarz miqdori noma’lum":d>0?"Qarzdorlik: "+d+" ming so‘m":"Qarz yo‘q")+'</div></div>'}).join(""):'<div class="em">'+(A.length?"O‘quvchi topilmadi":"Hozircha o‘quvchi yo‘q. Tepadagi tugma orqali qo‘shing")+'</div>';
  spg.innerHTML=L.length>PS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+PS,L.length)+' / '+L.length+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(sp<=1?" disabled":"")+' aria-label="Oldingi">\u2039</button>'+pnum(pages).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===sp?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(sp>=pages?" disabled":"")+' aria-label="Keyingi">\u203a</button></div>':(L.length?'<span class="pgi">'+L.length+' o‘quvchi</span>':'');
}
spg.addEventListener("click",function(e){var b=e.target.closest("button[data-p]");if(!b||b.disabled)return;var v=b.dataset.p;sp=v==="prev"?sp-1:v==="next"?sp+1:+v;srend(true);sgd.scrollTop=0});
function sdOpen(k,id,i){
  var r=sref(k,id,i);if(!r)return;sCur=r;sdConf=false;
  var s=r.s,o=r.o,p=PY2[s.pay],av2=document.getElementById("sdav"),pr=price(o,k),d=debtOf(r),paid=(s.paid!==undefined&&s.paid!=="")?(+s.paid||0):null;
  av2.textContent=s.name.charAt(0).toUpperCase();av2.style.setProperty("--t",COL[(s.name.charCodeAt(0)||0)%6]);
  document.getElementById("sdn").textContent=s.name;document.getElementById("sdp").textContent=s.phone||"Telefon kiritilmagan";
  var pay=(paid?esc(String(paid))+" ming so‘m ":"")+(p?'<span class="tag '+p[1]+'">'+p[0]+'</span>':"");
  var dh=d===null?'<span style="color:var(--mut)">Noma’lum</span>':d>0?'<span style="color:var(--r)">'+d+' ming so‘m</span>':'<span style="color:var(--c)">Qarz yo‘q</span>';
  var R=[["Telefon",s.phone||"—"],["Ota-ona telefoni",s.parent||"—"],["Yoshi",s.age?s.age+" yosh":"—"],[k==="g"?"Guruh":"Kurs",o.name]];
  if(k==="g")R.push(["O‘qituvchi",o.teacher],["Dars vaqti",(o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" · "+o.time]);
  else R.push(["Davomiyligi",o.m+" oy"],["O‘quvchilar",(o.st||[]).length+" ta"]);
  R.push(["To‘lov",pay||"—",1],["Kurs narxi",pr?pr+" ming so‘m":"—"],["Qarzdorlik",dh,1,"sdw dbt"]);
  var pct=pr&&paid!==null?Math.min(100,Math.round(paid/pr*100)):null;
  document.getElementById("sdg").innerHTML=R.map(function(x){return'<div class="sdi'+(x[3]?" "+x[3]:"")+'"><small>'+x[0]+'</small><b>'+(x[2]?x[1]:esc(x[1]))+'</b></div>'}).join("")
    +(pct!==null?'<div class="sdi sdw"><small>To‘lov jarayoni · '+pct+'%</small><div class="bar"><i style="width:'+pct+'%"></i></div></div>':'')
    +'<div class="sdi sdw"><small>Izoh</small><b>'+esc(s.note||"—")+'</b></div>';
  document.getElementById("sddl").textContent="O‘chirish";sdm.classList.add("on");
}
try{if(app.classList.contains("v-s"))srend(false)}catch(e){}
var tMode=null,tR=null,trm=document.getElementById("trm"),t1=document.getElementById("t1"),t2=document.getElementById("t2");
function fmtD(d){var p=String(d).split("-");return p.length===3?p[2]+"."+p[1]+"."+p[0]:d}
function tOpts(r){
  var gs=G.filter(function(g){return!(r.k==="g"&&g.id===r.o.id)}).map(function(g){var f=(g.st||[]).length>=g.cap;return'<option value="g:'+g.id+'"'+(f?" disabled":"")+'>'+esc(g.name)+(f?" (to‘lgan)":"")+'</option>'}).join("");
  var ks=K.filter(function(c){return!(r.k==="k"&&c.id===r.o.id)}).map(function(c){return'<option value="k:'+c.id+'">'+esc(c.name)+'</option>'}).join("");
  return(gs?'<optgroup label="Guruhlar">'+gs+'</optgroup>':"")+(ks?'<optgroup label="Kurslar">'+ks+'</optgroup>':"")}
function trOpen(mode){
  var r=sCur;if(!r)return;tMode=mode;tR=r;var s=r.s,o=r.o;
  document.getElementById("trt").textContent=mode==="mv"?"Boshqa joyga ko‘chirish":"To‘lov qabul qilish";
  document.getElementById("trsub").textContent=s.name;
  document.getElementById("tic").textContent=mode==="mv"?"\u21c4":"$";
  document.getElementById("tw1").style.display=mode==="mv"?"grid":"none";
  document.getElementById("tw2").style.display=mode==="mv"?"none":"grid";
  var info=document.getElementById("tinfo");
  if(mode==="mv"){t1.innerHTML=tOpts(r);info.innerHTML="Hozir: <b>"+esc(o.name)+"</b> ("+(r.k==="g"?"guruh":"kurs")+")"}
  else{t2.value="";var pr=price(o,r.k),d=debtOf(r);
    info.innerHTML="Kurs narxi: <b>"+(pr?pr+" ming so‘m":"—")+"</b><br>Qarzdorlik: <b>"+(d===null?"noma’lum":d>0?d+" ming so‘m":"yo‘q")+"</b>"}
  trm.classList.add("on");setTimeout(function(){(mode==="mv"?t1:t2).focus()},60);
}
function trClose(){trm.classList.remove("on");tMode=null;tR=null}
document.getElementById("sdpay").addEventListener("click",function(){trOpen("pay")});
document.getElementById("sdmv").addEventListener("click",function(){trOpen("mv")});
document.getElementById("trc").addEventListener("click",trClose);
trm.addEventListener("click",function(e){if(e.target===trm)trClose()});
t2.addEventListener("keydown",function(e){if(e.key==="Enter")document.getElementById("trs").click()});
document.addEventListener("keydown",function(e){if(e.key==="Escape"&&trm.classList.contains("on")){trClose();e.stopImmediatePropagation()}},true);
document.getElementById("trs").addEventListener("click",function(){
  var r=tR;if(!r||!sref(r.k,r.o.id,r.i)){trClose();return}
  if(tMode==="mv"){
    var v=t1.value;if(!v){tst("Ko‘chirish uchun boshqa bo‘sh guruh yoki kurs yo‘q");return}
    var pv=v.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0];if(!o2)return;
    o2.st=o2.st||[];
    if(pv[0]==="g"&&o2.st.length>=o2.cap){tst("Guruh to‘lgan");return}
    var s=r.o.st.splice(r.i,1)[0];r.o.n=r.o.st.length;
    if(s.paid!==undefined&&s.paid!=="")s.pay=pst(s.paid,price(o2,pv[0]));
    o2.st.push(s);o2.n=o2.st.length;
    gsave();ksave();trClose();sdClose();srend(false);
    sdOpen(pv[0],o2.id,o2.st.length-1);tst(s.name+" ko‘chirildi: "+o2.name);
  }else{
    var a=+t2.value;if(!(a>0)){t2.focus();return}
    var st=r.s,pr=price(r.o,r.k),base=(st.paid!==undefined&&st.paid!=="")?(+st.paid||0):(st.pay==="paid"?pr:0);
    st.paid=base+a;st.pay=pst(st.paid,pr);
    (st.hist=st.hist||[]).push({a:a,d:new Date().toISOString().slice(0,10)});
    gsave();ksave();trClose();srend(false);sdOpen(r.k,r.o.id,r.i);tst(st.name+": "+a+" ming so‘m to‘lov qabul qilindi");
  }
});
var _sd=sdOpen;
sdOpen=function(k,id,i){
  _sd(k,id,i);
  var r=sCur;if(r&&r.s.hist&&r.s.hist.length){
    document.getElementById("sdg").insertAdjacentHTML("beforeend",'<div class="sdi sdw"><small>To‘lovlar tarixi</small><div class="hl">'+r.s.hist.slice().reverse().map(function(h){return'<div><span>'+fmtD(h.d)+'</span><b>+'+h.a+' ming</b></div>'}).join("")+'</div></div>');
  }
};
var _rg=rend;
rend=function(a){_rg(a);gg.querySelectorAll(".gc").forEach(function(c){
  var g=G.filter(function(x){return x.id===+c.dataset.id})[0],gn=c.querySelector(".gn"),br=c.querySelector(".bar");
  if(!g||!gn)return;
  if(!(g.st&&g.st.length)){gn.innerHTML="";if(br)br.style.visibility="hidden"}
  else{var s2=gn.querySelector("span");if(s2)s2.textContent="o‘quvchi"}
})};
var _dr=drender;
drender=function(){
  _dr();
  var o=dobj,n=o.st.length,g=dk==="g";
  document.getElementById("dc").innerHTML=n?'<div class="dcr"><span><b>'+n+'</b> o‘quvchi</span>'+(g&&n>=o.cap?'<span class="tag o">Guruh to‘lgan</span>':'')+'</div>'+(g?'<div class="bar"><i style="width:'+Math.min(100,n/o.cap*100)+'%"></i></div>':''):'';
};
try{if(app.classList.contains("v-g"))rend(false)}catch(e){}
var SL=[];try{var _t=JSON.parse(localStorage.getItem("fst"));if(Array.isArray(_t))SL=_t}catch(e){}
var sStand=false;
function ssave(){if(!Array.isArray(SL))return;try{localStorage.setItem("fst",JSON.stringify(SL))}catch(e){}}
function gsave(){try{localStorage.setItem("fgr",JSON.stringify(G))}catch(e){}ssave()}
function ksave(){try{localStorage.setItem("fkr",JSON.stringify(K))}catch(e){}ssave()}
function own(s){return{id:0,name:"",st:SL,pr:s?(+s.price||0):0}}
function sst(p,pr){return pr>0?pst(p,pr):(p>0?"paid":undefined)}
function sref(k,id,i){var o=k==="s"?own((SL||[])[i]):(k==="g"?G:K).filter(function(x){return x.id===id})[0];return o&&o.st&&o.st[i]?{k:k,o:o,i:i,s:o.st[i]}:null}
var _pc=price;price=function(o,k){return k==="s"?((o&&o.pr)||0):_pc(o,k)};
var _db=debtOf;debtOf=function(x){if(x.k==="s"){var pr=price(x.o,"s");if(!pr)return null;return Math.max(0,pr-(+x.s.paid||0))}return _db(x)};
function sall(){var A=[];(SL||[]).forEach(function(s,i){A.push({s:s,k:"s",o:own(s),i:i})});G.forEach(function(g){(g.st||[]).forEach(function(s,i){A.push({s:s,k:"g",o:g,i:i})})});K.forEach(function(c){(c.st||[]).forEach(function(s,i){A.push({s:s,k:"k",o:c,i:i})})});return A}
function srend(a){
  var A=sall(),cn={all:A.length,paid:0,part:0,debt:0};A.forEach(function(x){if(cn[x.s.pay]!==undefined)cn[x.s.pay]++});
  sch.innerHTML=[["all","Hammasi"],["paid","To‘langan"],["part","Qisman"],["debt","Qarzdor"]].map(function(c){return'<button class="ch'+(sf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
  var L=A.filter(function(x){return(sf==="all"||x.s.pay===sf)&&(x.s.name+" "+(x.s.phone||"")+" "+x.o.name).toLowerCase().indexOf(sq)>-1});
  var key=sf+"|"+sq;if(key!==skp){sp=1;skp=key}
  var pages=Math.max(1,Math.ceil(L.length/PS));if(sp>pages)sp=pages;if(sp<1)sp=1;
  var from=(sp-1)*PS,P=L.slice(from,from+PS);
  sgd.innerHTML=P.length?P.map(function(x,i){
    var s=x.s,p=PY2[s.pay],d=debtOf(x),sub=[s.age?s.age+" yosh":"",s.parent?"Ota-ona: "+s.parent:""].filter(Boolean).join(" · ");
    var src=x.k==="s"?'<span style="color:var(--mut)">Guruhsiz</span>':'<div class="src"><span class="tag'+(x.k==="k"?" o":"")+'">'+(x.k==="g"?"Guruh":"Kurs")+'</span><span>'+esc(x.o.name)+'</span></div>';
    return'<div class="sc" data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';'+(a?'animation-delay:'+Math.min(i,12)*45+'ms':'animation:none')+'"><div class="sh"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div></div>'
     +'<div class="sm">'+src+(p?'<span class="tag '+p[1]+'">'+ptx(s,p)+'</span>':'')+'</div>'
     +'<div class="sm2">'+esc(sub||"Qo‘shimcha ma’lumot yo‘q")+'</div>'
     +'<div class="sm3 '+(d===null?"nu":d>0?"dn":"ok")+'">'+(d===null?"Qarz miqdori noma’lum":d>0?"Qarzdorlik: "+d+" ming so‘m":"Qarz yo‘q")+'</div></div>'}).join(""):'<div class="em">'+(A.length?"O‘quvchi topilmadi":"Hozircha o‘quvchi yo‘q. Tepadagi tugma orqali qo‘shing")+'</div>';
  spg.innerHTML=L.length>PS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+PS,L.length)+' / '+L.length+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(sp<=1?" disabled":"")+' aria-label="Oldingi">\u2039</button>'+pnum(pages).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===sp?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(sp>=pages?" disabled":"")+' aria-label="Keyingi">\u203a</button></div>':(L.length?'<span class="pgi">'+L.length+' o‘quvchi</span>':'');
}
var _sd3=sdOpen;
sdOpen=function(k,id,i){
  if(k!=="s"){_sd3(k,id,i);return}
  var r=sref(k,id,i);if(!r)return;sCur=r;sdConf=false;
  var s=r.s,p=PY2[s.pay],pr=+s.price||0,paid=+s.paid||0,d=debtOf(r),av2=document.getElementById("sdav");
  av2.textContent=s.name.charAt(0).toUpperCase();av2.style.setProperty("--t",COL[(s.name.charCodeAt(0)||0)%6]);
  document.getElementById("sdn").textContent=s.name;document.getElementById("sdp").textContent=s.phone||"Telefon kiritilmagan";
  var pay=(paid?esc(String(paid))+" ming so‘m ":"")+(p?'<span class="tag '+p[1]+'">'+p[0]+'</span>':"");
  var dh=d===null?'<span style="color:var(--mut)">Noma’lum</span>':d>0?'<span style="color:var(--r)">'+d+' ming so‘m</span>':'<span style="color:var(--c)">Qarz yo‘q</span>';
  var R=[["Telefon",s.phone||"—"],["Ota-ona telefoni",s.parent||"—"],["Yoshi",s.age?s.age+" yosh":"—"],["Holati","Guruhga biriktirilmagan"],["To‘lov",pay||"—",1],["Kelishilgan narx",pr?pr+" ming so‘m":"—"],["Qarzdorlik",dh,1,"sdw dbt"]];
  var pct=pr?Math.min(100,Math.round(paid/pr*100)):null;
  document.getElementById("sdg").innerHTML=R.map(function(x){return'<div class="sdi'+(x[3]?" "+x[3]:"")+'"><small>'+x[0]+'</small><b>'+(x[2]?x[1]:esc(x[1]))+'</b></div>'}).join("")
    +(pct!==null?'<div class="sdi sdw"><small>To‘lov jarayoni · '+pct+'%</small><div class="bar"><i style="width:'+pct+'%"></i></div></div>':'')
    +'<div class="sdi sdw"><small>Izoh</small><b>'+esc(s.note||"—")+'</b></div>'
    +(s.hist&&s.hist.length?'<div class="sdi sdw"><small>To‘lovlar tarixi</small><div class="hl">'+s.hist.slice().reverse().map(function(h){return'<div><span>'+fmtD(h.d)+'</span><b>+'+h.a+' ming</b></div>'}).join("")+'</div></div>':'');
  document.getElementById("sddl").textContent="O‘chirish";sdm.classList.add("on");
};
var _se=sEditOpen;
sEditOpen=function(k,id,i){
  _se(k,id,i);
  var s9=document.getElementById("a9w");
  if(k==="s"){document.getElementById("a8w").style.display="none";s9.style.display="grid";av(9).value=(sEdit&&sEdit.s.price)||""}else s9.style.display="none";
};
var _to=trOpen;
trOpen=function(mode){
  _to(mode);var r=tR;if(!r||r.k!=="s")return;
  var info=document.getElementById("tinfo");
  if(mode==="mv")info.innerHTML="Hozir: <b>hech qaysi guruh yoki kursga biriktirilmagan</b>";
  else{var pr=price(r.o,"s"),d=debtOf(r);info.innerHTML="Kelishilgan narx: <b>"+(pr?pr+" ming so‘m":"—")+"</b><br>Qarzdorlik: <b>"+(d===null?"noma’lum":d>0?d+" ming so‘m":"yo‘q")+"</b>"}
};
function dreset(){dform.classList.remove("on");dopen.textContent="+ O‘quvchi qo‘shish";sMode=false;sEdit=null;sStand=false;document.getElementById("a8w").style.display="none";document.getElementById("a9w").style.display="none";document.getElementById("ah3").textContent="Yangi o‘quvchi"}
function dclear(){d1.value="";d2.value="";[2,4,5,6,7,9].forEach(function(i){av(i).value=""})}
(function(){
  var b=document.getElementById("sadd"),nb=b.cloneNode(true);b.parentNode.replaceChild(nb,b);
  nb.addEventListener("click",function(){
    sMode=false;sEdit=null;sStand=true;
    document.getElementById("a8w").style.display="none";document.getElementById("a9w").style.display="grid";
    d1.disabled=d2.disabled=dab.disabled=false;dclear();
    document.getElementById("ah3").textContent="Yangi o‘quvchi";document.getElementById("ags").textContent="Hech qaysi guruh yoki kursga biriktirilmaydi";
    dform.classList.add("on");setTimeout(function(){d1.focus()},60);
  });
})();
function dadd(){
  var nm=d1.value.trim();if(!nm){d1.focus();return}
  var ln=av(2).value.trim(),full=nm+(ln?" "+ln:""),amt=av(6).value.trim();
  var data={name:full,phone:d2.value.trim(),parent:av(4).value.trim(),age:av(5).value.trim(),note:av(7).value.trim(),paid:amt===""?0:Math.max(0,+amt||0),date:new Date().toISOString().slice(0,10)};
  if(sStand){
    var pr=Math.max(0,+av(9).value||0);data.price=pr;data.pay=sst(data.paid,pr);
    SL.push(data);ssave();dreset();srend(false);tst(full+" qo‘shildi");return;
  }
  if(sEdit){
    var r=sEdit,s=r.o.st[r.i];if(!s){dreset();return}
    data.date=s.date||data.date;
    if(r.k==="s"){
      var pr2=Math.max(0,+av(9).value||0);data.price=pr2;data.pay=sst(data.paid,pr2);
      for(var q in data)s[q]=data[q];
      if(data.pay===undefined)delete s.pay;
      ssave();dreset();srend(false);tst(full+" yangilandi");return;
    }
    var pv=av(8).value.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0]||r.o;
    if(amt===""&&s.paid===undefined){delete data.paid;data.pay=s.pay||"debt"}else data.pay=pst(data.paid,price(o2,pv[0]));
    if(o2!==r.o){
      r.o.st.splice(r.i,1);r.o.n=r.o.st.length;o2.st=o2.st||[];o2.st.push(data);o2.n=o2.st.length;
    }else{for(var q2 in data)s[q2]=data[q2]}
    gsave();ksave();dreset();srend(false);tst(full+" yangilandi");return;
  }
  var o=dobj;if(!o)return;o.st=o.st||[];
  data.pay=pst(data.paid,price(o,dk));
  o.st.push(data);o.n=o.st.length;
  if(dk==="g")gsave();else ksave();
  if(dk==="g")rend(false);else krend(false);drender();
  dreset();tst(nm+" qo‘shildi");
}
function fixDates(){
  var t=new Date().toISOString().slice(0,10),ch=false;
  var f=function(s){if(!s.date){s.date=(s.hist&&s.hist[0]&&s.hist[0].d)||t;ch=true}};
  (SL||[]).forEach(f);G.forEach(function(g){(g.st||[]).forEach(f)});K.forEach(function(c){(c.st||[]).forEach(f)});
  if(ch){try{gsave();ksave()}catch(e){}}
}
function sall(){fixDates();var A=[];for(var j=(SL||[]).length-1;j>=0;j--)A.push({s:SL[j],k:"s",o:own(SL[j]),i:j});G.forEach(function(g){(g.st||[]).forEach(function(s,i){A.push({s:s,k:"g",o:g,i:i})})});K.forEach(function(c){(c.st||[]).forEach(function(s,i){A.push({s:s,k:"k",o:c,i:i})})});return A}
function srend(a){
  var A=sall(),cn={all:A.length,paid:0,part:0,debt:0};A.forEach(function(x){if(cn[x.s.pay]!==undefined)cn[x.s.pay]++});
  sch.innerHTML=[["all","Hammasi"],["paid","To‘langan"],["part","Qisman"],["debt","Qarzdor"]].map(function(c){return'<button class="ch'+(sf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
  var L=A.filter(function(x){return(sf==="all"||x.s.pay===sf)&&(x.s.name+" "+(x.s.phone||"")+" "+x.o.name+" "+(x.o.course||"")).toLowerCase().indexOf(sq)>-1});
  var key=sf+"|"+sq;if(key!==skp){sp=1;skp=key}
  var pages=Math.max(1,Math.ceil(L.length/PS));if(sp>pages)sp=pages;if(sp<1)sp=1;
  var from=(sp-1)*PS,P=L.slice(from,from+PS);
  sgd.innerHTML=P.length?P.map(function(x,i){
    var s=x.s,p=PY2[s.pay],d=debtOf(x);
    var crs=x.k==="g"?x.o.course:x.k==="k"?x.o.name:"Kursga biriktirilmagan";
    var meta="Sana: "+fmtD(s.date||"")+(x.k==="g"?" · Guruh: "+x.o.name:x.k==="s"?" · Guruhsiz":"");
    return'<div class="sc" data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';'+(a?'animation-delay:'+Math.min(i,12)*45+'ms':'animation:none')+'"><div class="sh"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div></div>'
     +'<div class="sm"><div class="src"><span class="tag o">Kurs</span><span>'+esc(crs)+'</span></div>'+(p?'<span class="tag '+p[1]+'">'+ptx(s,p)+'</span>':'')+'</div>'
     +'<div class="sm2">'+esc(meta)+'</div>'
     +'<div class="sm3 '+(d===null?"nu":d>0?"dn":"ok")+'">'+(d===null?"Qarz miqdori noma’lum":d>0?"Qarzdorlik: "+d+" ming so‘m":"Qarz yo‘q")+'</div></div>'}).join(""):'<div class="em">'+(A.length?"O‘quvchi topilmadi":"Hozircha o‘quvchi yo‘q. Tepadagi tugma orqali qo‘shing")+'</div>';
  spg.innerHTML=L.length>PS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+PS,L.length)+' / '+L.length+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(sp<=1?" disabled":"")+' aria-label="Oldingi">\u2039</button>'+pnum(pages).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===sp?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(sp>=pages?" disabled":"")+' aria-label="Keyingi">\u203a</button></div>':(L.length?'<span class="pgi">'+L.length+' o‘quvchi</span>':'');
}
var _sd4=sdOpen;
sdOpen=function(k,id,i){
  _sd4(k,id,i);
  var r=sCur;if(!r)return;
  var crs=k==="g"?r.o.course:k==="k"?r.o.name:"Kursga biriktirilmagan";
  document.getElementById("sdg").insertAdjacentHTML("afterbegin",'<div class="sdi"><small>Kurs</small><b>'+esc(crs||"—")+'</b></div><div class="sdi"><small>Qo‘shilgan sana</small><b>'+esc(fmtD(r.s.date||"—"))+'</b></div>');
};
try{if(app.classList.contains("v-s"))srend(false)}catch(e){}
var ICN={ph:'<path d="M5 4h4l2 5-2.5 1.5a11 11 0 005 5L15 13l5 2v4a2 2 0 01-2 2A16 16 0 013 6a2 2 0 012-2z"/>',us:'<circle cx="9" cy="8" r="3.5"/><path d="M2.5 20c0-4 3-6 6.5-6s6.5 2 6.5 6M16 4.5a3.5 3.5 0 010 7M18 14c2.5.6 3.5 2.5 3.5 6"/>',ag:'<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4.5 3.5-7 8-7s8 2.5 8 7"/>',bk:'<path d="M3.5 5.5C6 4 9 4.2 12 6.2c3-2 6-2.2 8.5-.7V19c-2.5-1.5-5.5-1.3-8.5.7-3-2-6-2.2-8.5-.7zM12 6.2v13.5"/>',cal:'<rect x="3.5" y="5" width="17" height="15.5" rx="3"/><path d="M3.5 10h17M8 3v4M16 3v4"/>',clk:'<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>',nt:'<rect x="5" y="4" width="14" height="17" rx="2.5"/><path d="M9 9h6M9 13h6M9 17h3"/>',wl:'<rect x="3" y="6" width="18" height="13" rx="3"/><path d="M3 10.5h18M7 15h4"/>',tg:'<path d="M3 12V4h8l9 9-8 8z"/><path d="M7.5 8h.01"/>',wr:'<path d="M12 4l9 16H3zM12 10v4M12 17v.5"/>'};
function ic(n){return'<svg viewBox="0 0 24 24">'+ICN[n]+'</svg>'}
sdOpen=function(k,id,i){
  var r=sref(k,id,i);if(!r)return;sCur=r;sdConf=false;
  var s=r.s,o=r.o,p=PY2[s.pay],pr=price(o,k),d=debtOf(r),paid=(s.paid!==undefined&&s.paid!=="")?(+s.paid||0):null;
  var crs=k==="g"?o.course:k==="k"?o.name:"Kursga biriktirilmagan",grp=k==="g"?o.name:"Guruhsiz";
  var av2=document.getElementById("sdav");av2.textContent=s.name.charAt(0).toUpperCase();
  document.getElementById("sdn").textContent=s.name;document.getElementById("sdp").textContent=s.phone||"Telefon kiritilmagan";
  var cc=document.getElementById("sdc");if(!cc){cc=document.createElement("div");cc.id="sdc";cc.className="sh-chips";document.getElementById("sdp").parentNode.appendChild(cc)}
  cc.innerHTML='<span class="chip">'+esc(crs)+'</span><span class="chip">'+esc(grp)+'</span><span class="chip">'+esc(fmtD(s.date||""))+'</span>'+(p?'<span class="chip st '+p[1]+'">'+p[0]+'</span>':'');
  var pct=(paid!==null&&pr)?Math.min(100,Math.round(paid/pr*100)):(s.pay==="paid"?100:0);
  var num=function(v){return'<span data-n="'+v+'">0</span><em>ming so‘m</em>'};
  var paidH=paid!==null?num(paid):(s.pay==="paid"?"To‘langan":"—");
  var prH=pr?num(pr):"—";
  var dH=d===null?"Noma’lum":d>0?num(d):"Qarz yo‘q";
  var dc=d===null?"#8b8f9c":d>0?"#e5484d":"#10a37f";
  var dl=function(n,x){return'style="animation-delay:'+(n*80)+'ms"'};
  var rows=[["bk","Kurs",crs],["us","Guruh",grp]];
  if(k==="g")rows.push(["ag","O‘qituvchi",o.teacher],["clk","Dars vaqti",(o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" · "+o.time]);
  if(k==="k")rows.push(["clk","Davomiyligi",o.m+" oy"]);
  rows.push(["ph","Telefon",s.phone||"—"],["us","Ota-ona telefoni",s.parent||"—"],["ag","Yoshi",s.age?s.age+" yosh":"—"],["cal","Qo‘shilgan sana",fmtD(s.date||"—")]);
  var hist=(s.hist||[]).slice(),sum=hist.reduce(function(a,h){return a+(+h.a||0)},0),tl=[];
  hist.reverse().forEach(function(h){tl.push(["+"+h.a+" ming so‘m",fmtD(h.d)+(h.m?" · "+mlabel(h.m)+" uchun":"")])});
  if(paid&&paid-sum>0)tl.push(["+"+(paid-sum)+" ming so‘m",fmtD(s.date||"")+" · dastlabki to‘lov"]);
  document.getElementById("sdg").innerHTML=
   '<div class="sx-stats"><div class="sx-ring"><svg viewBox="0 0 120 120"><circle class="rb" cx="60" cy="60" r="48"/><circle class="rf" id="sxr" cx="60" cy="60" r="48" stroke="'+(pct>=100?"#10a37f":pct>0?"#f0a42c":"#e5484d")+'" stroke-dasharray="301.6" stroke-dashoffset="301.6"/></svg><div class="rt"><b><span data-n="'+pct+'">0</span>%</b><small>to‘langan</small></div></div>'
   +'<div class="sx-card" style="--t:#10a37f;animation-delay:80ms"><span class="ii">'+ic("wl")+'</span><small>To‘langan</small><b>'+paidH+'</b></div>'
   +'<div class="sx-card" style="--t:#3b5bff;animation-delay:160ms"><span class="ii">'+ic("tg")+'</span><small>'+(k==="s"?"Kelishilgan narx":"Kurs narxi")+'</small><b>'+prH+'</b></div>'
   +'<div class="sx-card" style="--t:'+dc+';animation-delay:240ms"><span class="ii">'+ic("wr")+'</span><small>Qarzdorlik</small><b style="color:'+(d>0?"var(--r)":d===0?"var(--c)":"var(--mut)")+'">'+dH+'</b></div></div>'
   +'<div class="sx-cols"><div class="sx-box" '+dl(4)+'><h4>Ma’lumotlar</h4><div class="sx-list">'+rows.map(function(x){return'<div class="ir"><span class="ii">'+ic(x[0])+'</span><div><small>'+x[1]+'</small><b>'+esc(x[2])+'</b></div></div>'}).join("")+'</div></div>'
   +'<div class="sx-box" '+dl(5)+'><h4>To‘lovlar tarixi</h4>'+(tl.length?'<div class="sx-tl">'+tl.map(function(t,n){return'<div class="tli" style="animation-delay:'+(500+n*80)+'ms"><i></i><b>'+esc(t[0])+'</b><small>'+esc(t[1])+'</small></div>'}).join("")+'</div>':'<div class="tl-empty">Hozircha to‘lov kiritilmagan</div>')+'</div></div>'
   +'<div class="sx-box sx-note" '+dl(6)+'><h4>Izoh</h4><p>'+esc(s.note||"Izoh yo‘q")+'</p></div>';
  document.getElementById("sddl").textContent="O‘chirish";sdm.classList.add("on");
  requestAnimationFrame(function(){
    document.getElementById("sdg").querySelectorAll("[data-n]").forEach(function(el){count(el,+el.dataset.n,0,1200)});
    var rf=document.getElementById("sxr");if(rf)rf.style.strokeDashoffset=String(301.6*(1-pct/100));
  });
};
(function(){
  var old=document.getElementById("da"),nb=old.cloneNode(true);
  old.parentNode.replaceChild(nb,old);dab=nb;
  var _dadd=dadd;
  dadd=function(){try{_dadd()}catch(e){tst("Saqlashda xatolik: "+(e&&e.message?e.message:e))}};
  nb.addEventListener("click",function(){dadd()});
})();
(function(){
  var b=document.getElementById("sded"),nb=b.cloneNode(true);b.parentNode.replaceChild(nb,b);
  nb.addEventListener("click",function(){var r=sCur;if(!r)return;sEditOpen(r.k,r.o.id,r.i)});
  var _d3=dadd;
  dadd=function(){
    var keep=(sEdit&&sCur&&sdm.classList.contains("on"))?sCur.s:null;
    var ln=av(2).value.trim(),nm=d1.value.trim()+(ln?" "+ln:"");
    _d3();
    if(keep&&!dform.classList.contains("on")){
      var f=sall().filter(function(x){return x.s===keep||(x.s.name===nm&&x.s.date===keep.date)})[0];
      if(f)sdOpen(f.k,f.o.id,f.i);
    }
  };
})();
(function(){
  var _d4=dadd;
  dadd=function(){
    var was=sStand;_d4();
    if(was&&!dform.classList.contains("on")){
      sf="all";sq="";var q=document.getElementById("sq");if(q)q.value="";sp=1;skp=sf+"|"+sq;
      srend(false);sgd.scrollTop=0;
      var c=sgd.querySelector('.sc[data-k="s"][data-i="'+(SL.length-1)+'"]');
      if(c){c.classList.add("flash");setTimeout(function(){c.classList.remove("flash")},2600)}
    }
  };
})();
(function(){
  var ck=document.createElement("div");ck.className="md";ck.id="ckm";
  ck.innerHTML='<div class="ckw"><div class="paper"><div class="zt"></div><div class="pbody" id="ckb"></div><div class="zz"></div></div><div class="ckbt"><button id="ckx">Yopish</button><button id="ckcp">Nusxalash</button><button class="add" id="ckpr">Chop etish</button></div></div>';
  document.body.appendChild(ck);
  var pp=document.createElement("div");pp.id="ckprint";document.body.appendChild(pp);
  var cur=null;
  function nextChek(){var n=1000;try{n=(+localStorage.getItem("fck")||1000)+1;localStorage.setItem("fck",String(n))}catch(e){n=Math.floor(Date.now()/1000)%1000000}return n}
  function pad(n){return String(n).padStart(6,"0")}
  function sumA(a){return a.reduce(function(s,x){return s+(+x.a||0)},0)}
  function chekData(r,e){
    var s=r.s,o=r.o,k=r.k,pr=price(o,k),h=s.hist||[],paid=+s.paid||0,base=Math.max(0,paid-sumA(h)),sv=false;
    var idx=e.init?-1:h.indexOf(e),upto=e.init?base:base+sumA(h.slice(0,Math.max(0,idx)+1));
    if(e.init){if(!s.n0){s.n0=nextChek();sv=true}e.n=s.n0}else if(!e.n){e.n=nextChek();sv=true}
    if(sv){try{gsave();ksave()}catch(x){}}
    var rem=pr?Math.max(0,pr-upto):null;
    return{no:e.n,date:fmtD(e.d||s.date||""),time:e.t||"",month:e.m?mlabel(e.m):"",name:s.name,phone:s.phone||"",
      crs:k==="g"?o.course:k==="k"?o.name:"Kursga biriktirilmagan",grp:k==="g"?o.name:"Guruhsiz",
      teacher:k==="g"?o.teacher:"",sched:k==="g"?((o.days==="Du-Chor-Ju"?"D, CH, J":"S, P, Sh")+" "+o.time):(k==="k"?o.m+" oy":""),
      pr:pr,a:+e.a||0,upto:upto,rem:rem,st:upto<=0?"Qarzdor":(pr&&upto<pr)?"Qisman":"To‘langan"};
  }
  function chekHTML(d){
    var bars="";for(var i=0;i<40;i++)bars+='<i style="width:'+(1+Math.floor(rnd(d.no*7+i)*3))+'px"></i>';
    return'<div class="ck-h"><b>FERDINANT</b><small>O‘quv markazi · CRM</small></div><div class="ck-t">TO‘LOV CHEKI</div>'
     +'<div class="ck-m"><span>Chek №</span><b>'+pad(d.no)+'</b></div><div class="ck-m"><span>Sana</span><b>'+esc(d.date+(d.time?"  "+d.time:""))+'</b></div>'+(d.month?'<div class="ck-m"><span>Qaysi oy uchun</span><b>'+esc(d.month)+'</b></div>':'')
     +'<div class="ck-c"><small>O‘QUVCHI</small><b>'+esc(d.name)+'</b><span>'+esc(d.phone||"Telefon yo‘q")+'</span></div>'
     +'<div class="ck-c"><small>KURS</small><b>'+esc(d.crs)+'</b><span>'+(d.pr?'Narxi: '+d.pr+' ming so‘m':'Narx kiritilmagan')+'</span></div>'
     +'<div class="ck-c"><small>GURUH</small><b>'+esc(d.grp)+'</b><span>'+esc([d.teacher,d.sched].filter(Boolean).join(" · ")||"—")+'</span></div>'
     +'<div class="ck-big"><span>TO‘LOV SUMMASI</span><b>'+d.a+' ming so‘m</b></div>'
     +'<div class="ck-m"><span>Jami to‘langan</span><b>'+d.upto+' ming so‘m</b></div>'
     +'<div class="ck-m"><span>Qarzdorlik</span><b>'+(d.rem===null?"noma’lum":d.rem>0?d.rem+" ming so‘m":"yo‘q")+'</b></div>'
     +'<div class="ck-m"><span>Holati</span><b class="st">'+d.st+'</b></div>'
     +'<div class="ck-bc">'+bars+'</div><div class="ck-f">Rahmat! Ferdinant bilan o‘qing.</div>';
  }
  function chekText(d){
    return["FERDINANT · TO‘LOV CHEKI","Chek №: "+pad(d.no),"Sana: "+d.date+(d.time?" "+d.time:""),"Oy: "+(d.month||"—"),"","O‘quvchi: "+d.name+(d.phone?" ("+d.phone+")":""),"Kurs: "+d.crs+(d.pr?" ("+d.pr+" ming so‘m)":""),"Guruh: "+d.grp+(d.teacher?" · "+d.teacher:"")+(d.sched?" · "+d.sched:""),"","To‘lov: "+d.a+" ming so‘m","Jami to‘langan: "+d.upto+" ming so‘m","Qarzdorlik: "+(d.rem===null?"noma’lum":d.rem>0?d.rem+" ming so‘m":"yo‘q"),"Holati: "+d.st].join("\n");
  }
  function showChek(r,e){
    var d=chekData(r,e);cur=d;
    document.getElementById("ckb").innerHTML=chekHTML(d);
    ck.classList.add("on");
  }
  window.showChek=showChek;function closeCk(){ck.classList.remove("on")}
  document.getElementById("ckx").addEventListener("click",closeCk);
  ck.addEventListener("click",function(e){if(e.target===ck)closeCk()});
  document.addEventListener("keydown",function(e){if(e.key==="Escape"&&ck.classList.contains("on")){closeCk();e.stopImmediatePropagation()}},true);
  document.getElementById("ckcp").addEventListener("click",function(){if(!cur)return;copyTxt(chekText(cur)).then(function(ok){tst(ok?"Chek nusxalandi":"Nusxalab bo‘lmadi")})});
  document.getElementById("ckpr").addEventListener("click",function(){
    pp.innerHTML='<div class="paper"><div class="pbody">'+document.getElementById("ckb").innerHTML+'</div></div>';
    document.body.classList.add("pck");
    var done=function(){document.body.classList.remove("pck")};
    window.addEventListener("afterprint",done,{once:true});
    try{window.print()}catch(e){done();tst("Chop etish uchun Ctrl+P bosing")}
  });
  document.getElementById("sdg").addEventListener("click",function(ev){
    var t=ev.target.closest(".tli");if(!t||!sCur)return;
    var r=sref(sCur.k,sCur.o.id,sCur.i);if(!r)return;
    var h=r.s.hist||[],n=Array.prototype.indexOf.call(t.parentNode.children,t),e;
    if(n<h.length)e=h[h.length-1-n];else e={a:Math.max(0,(+r.s.paid||0)-sumA(h)),d:r.s.date,init:true};
    showChek(r,e);
  });
  var b=document.getElementById("trs"),nb=b.cloneNode(true);b.parentNode.replaceChild(nb,b);
  nb.addEventListener("click",function(){
    var r=tR;if(!r||!sref(r.k,r.o.id,r.i)){trClose();return}
    if(tMode==="mv"){
      var v=t1.value;if(!v){tst("Ko‘chirish uchun boshqa guruh yoki kurs yo‘q");return}
      var pv=v.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0];if(!o2)return;
      o2.st=o2.st||[];
      var s=r.o.st.splice(r.i,1)[0];r.o.n=r.o.st.length;
      if(s.paid!==undefined&&s.paid!=="")s.pay=pst(s.paid,price(o2,pv[0]));
      o2.st.push(s);o2.n=o2.st.length;
      gsave();ksave();trClose();sdClose();srend(false);
      sdOpen(pv[0],o2.id,o2.st.length-1);tst(s.name+" ko‘chirildi: "+o2.name);
    }else{
      var a=+t2.value;if(!(a>0)){t2.focus();return}
      var st=r.s,pr=price(r.o,r.k),base=(st.paid!==undefined&&st.paid!=="")?(+st.paid||0):(st.pay==="paid"?pr:0);
      st.paid=base+a;st.pay=pst(st.paid,pr);
      var en={a:a,d:new Date().toISOString().slice(0,10),t:new Date().toTimeString().slice(0,5),n:nextChek()};
      (st.hist=st.hist||[]).push(en);
      gsave();ksave();trClose();srend(false);sdOpen(r.k,r.o.id,r.i);
      tst(st.name+": "+a+" ming so‘m to‘lov qabul qilindi");
      var r2=sref(r.k,r.o.id,r.i);if(r2)showChek(r2,en);
    }
  });
})();
(function(){
  var pf="all",pqs="",ppn=1,PPS=10,pkey="";
  var pch=document.getElementById("pch"),pl=document.getElementById("pl"),pst=document.getElementById("pst"),ppg=document.getElementById("ppg");
  function cat(x){var d=debtOf(x),s=x.s;if(d>0||(d===null&&s.pay==="debt"))return"debt";if(s.pay==="part")return"part";if(s.pay==="paid"||d===0)return"paid";return"nu"}
  function pnum2(N,c){if(N<=7){var a=[];for(var i=1;i<=N;i++)a.push(i);return a}
    var set={1:1};set[N]=1;set[c-1]=1;set[c]=1;set[c+1]=1;
    var ks=Object.keys(set).map(Number).filter(function(n){return n>=1&&n<=N}).sort(function(a,b){return a-b}),o=[];
    ks.forEach(function(n,i){if(i&&n-ks[i-1]>1)o.push("\u2026");o.push(n)});return o}
  function prend(a){
    var A=sall(),tp=0,td=0,nd=0,nc=0,cn={all:A.length,debt:0,part:0,paid:0};
    A.forEach(function(x){
      var s=x.s,h=s.hist||[],sm=h.reduce(function(t,e){return t+(+e.a||0)},0),d=debtOf(x),c=cat(x);
      tp+=(+s.paid||0);if(d>0)td+=d;if(c==="debt")nd++;nc+=h.length+(((+s.paid||0)-sm)>0?1:0);
      if(cn[c]!==undefined)cn[c]++;
    });
    var card=function(ico,col,lab,val,unit,i){return'<div class="pcd" style="--t:'+col+';animation-delay:'+(i*70)+'ms"><span class="ii" style="--t:'+col+'">'+ic(ico)+'</span><div><small>'+lab+'</small><b><span data-n="'+val+'">'+fmt(val,0)+'</span><em>'+unit+'</em></b></div></div>'};
    pst.innerHTML=card("wl","#10a37f","Jami to‘langan",tp,"ming so‘m",0)+card("wr","#e5484d","Jami qarzdorlik",td,"ming so‘m",1)+card("us","#f0a42c","Qarzdorlar",nd,"ta",2)+card("nt","#3b5bff","To‘lovlar soni",nc,"ta",3);
    if(a)pst.querySelectorAll("[data-n]").forEach(function(el){count(el,+el.dataset.n,0,1000)});
    pch.innerHTML=[["all","Hammasi"],["debt","Qarzdor"],["part","Qisman"],["paid","To‘langan"]].map(function(c){return'<button class="ch'+(pf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
    var L=A.filter(function(x){return(pf==="all"||cat(x)===pf)&&(x.s.name+" "+(x.s.phone||"")+" "+(x.o.name||"")+" "+(x.o.course||"")).toLowerCase().indexOf(pqs)>-1});
    L.sort(function(x,y){var dx=debtOf(x),dy=debtOf(y),ax=dx>0?dx:-1,ay=dy>0?dy:-1;if(ax!==ay)return ay-ax;return x.s.name.localeCompare(y.s.name)});
    var key=pf+"|"+pqs;if(key!==pkey){ppn=1;pkey=key}
    var pages=Math.max(1,Math.ceil(L.length/PPS));if(ppn>pages)ppn=pages;
    var from=(ppn-1)*PPS,P=L.slice(from,from+PPS);
    var TG={debt:["Qarzdor","r"],part:["Qisman","o"],paid:["To‘langan","w"]};
    pl.innerHTML=P.length?P.map(function(x,i){
      var s=x.s,d=debtOf(x),c=cat(x),t=TG[c],crs=x.k==="g"?x.o.course:x.k==="k"?x.o.name:"Kursga biriktirilmagan",grp=x.k==="g"?x.o.name:"Guruhsiz";
      var dh=d===null?'<b>Noma’lum</b><span>narx kiritilmagan</span>':d>0?'<b>'+d+' ming so‘m</b><span>Qarzi bor</span>':'<b>Qarz yo‘q</b><span>Qarzi yo‘q</span>';
      return'<div class="pr" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';animation-delay:'+(Math.min(i,10)*40)+'ms"><div class="pc1"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div></div>'
       +'<div class="pc2"><b>'+esc(crs)+'</b><span>'+esc(grp)+'</span></div>'
       +'<div class="pc3"><b>'+(+s.paid>0?(+s.paid)+' ming':'—')+'</b><span>to‘langan</span></div>'
       +'<div class="pc4 '+(d===null?"nu":d>0?"dn":"ok")+'">'+dh+'</div>'
       +'<div>'+(t?'<span class="tag '+t[1]+'">'+t[0]+'</span>':'<span style="color:var(--mut)">—</span>')+'</div>'
       +'<div><button class="pbtn2" data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'">+ To‘lov</button></div></div>'}).join(""):'<div class="em" style="padding:50px 10px">'+(A.length?"Hech narsa topilmadi":"Hozircha o‘quvchi yo‘q. Avval O‘quvchilar bo‘limidan qo‘shing")+'</div>';
    ppg.innerHTML=L.length>PPS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+PPS,L.length)+' / '+L.length+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(ppn<=1?" disabled":"")+'>\u2039</button>'+pnum2(pages,ppn).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===ppn?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(ppn>=pages?" disabled":"")+'>\u203a</button></div>':(L.length?'<span class="pgi">'+L.length+' o‘quvchi</span>':'');
  }
  pch.addEventListener("click",function(e){var b=e.target.closest(".ch");if(b){pf=b.dataset.f;prend(false)}});
  document.getElementById("pqy").addEventListener("input",function(e){pqs=e.target.value.trim().toLowerCase();prend(false)});
  ppg.addEventListener("click",function(e){var b=e.target.closest("button[data-p]");if(!b||b.disabled)return;var v=b.dataset.p;ppn=v==="prev"?ppn-1:v==="next"?ppn+1:+v;prend(false);pl.scrollTop=0});
  pl.addEventListener("click",function(e){
    var b=e.target.closest(".pbtn2");if(!b)return;
    var r=sref(b.dataset.k,+b.dataset.id,+b.dataset.i);if(!r)return;
    sCur=r;trOpen("pay");
  });
  var _sr=srend;srend=function(a){_sr(a);if(app.classList.contains("v-p"))prend(false)};
  var _sdo=sdOpen;sdOpen=function(k,id,i){if(app.classList.contains("v-p"))return;_sdo(k,id,i)};
  var _v3=view;
  view=function(v){
    if(v==="p"){
      app.classList.remove("v-g","v-k","v-s");app.classList.add("v-p");
      document.querySelectorAll(".nv[data-v]").forEach(function(b){b.classList.toggle("on",b.dataset.v==="p")});
      tt.textContent="To‘lovlar";ts.textContent="Ferdinant CRM · to‘lovlar va qarzdorlik";
      prend(true);try{localStorage.setItem("fv","p")}catch(e){}return}
    app.classList.remove("v-p");_v3(v)};
  var sv=null;try{sv=localStorage.getItem("fv")}catch(e){}
  if(sv==="p")view("p");
})();
(function(){
  var DPS=9,dpg=1,dprev=null,dlastN=0,dl=document.getElementById("dl");
  var box=document.createElement("div");box.className="pg";box.id="dpgr";dl.insertAdjacentElement("afterend",box);
  function nums(N,c){if(N<=7){var a=[];for(var i=1;i<=N;i++)a.push(i);return a}
    var set={1:1};set[N]=1;set[c-1]=1;set[c]=1;set[c+1]=1;
    var ks=Object.keys(set).map(Number).filter(function(n){return n>=1&&n<=N}).sort(function(a,b){return a-b}),o=[];
    ks.forEach(function(n,i){if(i&&n-ks[i-1]>1)o.push("\u2026");o.push(n)});return o}
  var _dr2=drender;
  drender=function(){
    _dr2();
    var o=dobj,n=o.st.length,pages=Math.max(1,Math.ceil(n/DPS));
    if(dobj!==dprev){dpg=1;dprev=dobj}else if(n>dlastN){dpg=pages}
    dlastN=n;if(dpg>pages)dpg=pages;if(dpg<1)dpg=1;
    var from=(dpg-1)*DPS;
    Array.prototype.forEach.call(dl.querySelectorAll("li:not(.dem)"),function(li,i){li.style.display=(i>=from&&i<from+DPS)?"":"none"});
    dl.scrollTop=0;
    box.innerHTML=n>DPS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+DPS,n)+' / '+n+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(dpg<=1?" disabled":"")+'>\u2039</button>'+nums(pages,dpg).map(function(x){return x==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(x===dpg?" on":"")+'" data-p="'+x+'">'+x+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(dpg>=pages?" disabled":"")+'>\u203a</button></div>':'';
  };
  box.addEventListener("click",function(e){
    var b=e.target.closest("button[data-p]");if(!b||b.disabled)return;
    var v=b.dataset.p;dpg=v==="prev"?dpg-1:v==="next"?dpg+1:+v;
    var keepPrev=dprev,keepN=dlastN;drender();dprev=keepPrev;dlastN=keepN;
  });
  var _od2=openD;openD=function(k,id){dprev=null;_od2(k,id)};
})();
(function(){
  var _sr9=srend;
  srend=function(a){
    _sr9(a);
    sgd.querySelectorAll(".sc").forEach(function(c){
      var r=sref(c.dataset.k,+c.dataset.id,+c.dataset.i);if(!r)return;
      var s=r.s,ok=(+s.paid>0)||s.pay==="paid"||s.pay==="part";
      var sm=c.querySelector(".sm");if(!sm)return;
      Array.prototype.filter.call(sm.children,function(e){return e.classList.contains("tag")}).forEach(function(e){e.remove()});
      sm.insertAdjacentHTML("beforeend",'<span class="tag pbdg '+(ok?"w":"r")+'">'+(ok?"\u2713 To‘lov qilgan":"To‘lov qilmagan")+'</span>');
      c.classList.add(ok?"pok":"pno");
    });
  };
  try{if(app.classList.contains("v-s"))srend(false)}catch(e){}
})();
(function(){
  var ptab="d",hq="",hp=1,HPS=10,hkey="",cur=[];
  var pv=document.getElementById("pv"),tb=pv.querySelector(".gt"),pch=document.getElementById("pch"),plw=pv.querySelector(".plw"),ppg=document.getElementById("ppg"),inp=document.getElementById("pqy");
  var tabs=document.createElement("div");tabs.className="ptabs";
  tabs.innerHTML='<button class="ptb on" data-t="d">Qarzdorlik</button><button class="ptb" data-t="h">To‘lovlar tarixi <b id="hcn">0</b></button>';
  tb.insertBefore(tabs,tb.firstChild);
  var hw=document.createElement("div");hw.className="plw";hw.id="hlw";hw.style.display="none";
  hw.innerHTML='<div class="hh hr"><span>Sana</span><span>O‘quvchi</span><span>Summa</span><span>Chek №</span><span></span></div><div class="pl" id="hl"></div>';
  plw.parentNode.insertBefore(hw,plw.nextSibling);
  var hpg=document.createElement("div");hpg.className="pg";hpg.id="hpg";hpg.style.display="none";ppg.parentNode.insertBefore(hpg,ppg.nextSibling);
  var hl=document.getElementById("hl");
  function sumA(a){return a.reduce(function(t,x){return t+(+x.a||0)},0)}
  function pad(n){return n?String(n).padStart(6,"0"):"—"}
  function nums(N,c){if(N<=7){var a=[];for(var i=1;i<=N;i++)a.push(i);return a}
    var set={1:1};set[N]=1;set[c-1]=1;set[c]=1;set[c+1]=1;
    var ks=Object.keys(set).map(Number).filter(function(n){return n>=1&&n<=N}).sort(function(a,b){return a-b}),o=[];
    ks.forEach(function(n,i){if(i&&n-ks[i-1]>1)o.push("\u2026");o.push(n)});return o}
  function collect(){
    var R=[];
    sall().forEach(function(x){
      var s=x.s,h=s.hist||[],base=Math.max(0,(+s.paid||0)-sumA(h));
      h.forEach(function(e){R.push({x:x,e:e,init:false,d:e.d||s.date||"",t:e.t||""})});
      if(base>0)R.push({x:x,e:{a:base,d:s.date,init:true,n:s.n0},init:true,d:s.date||"",t:""});
    });
    R.sort(function(a,b){var ka=a.d+" "+(a.t||"00:00"),kb=b.d+" "+(b.t||"00:00");return ka<kb?1:ka>kb?-1:0});
    return R;
  }
  function delPay(r){
    var x=r.x,s=x.s,e=r.e,paid=+s.paid||0,h=s.hist||[];
    if(!r.init){var i=h.indexOf(e);if(i>-1)h.splice(i,1)}
    s.paid=Math.max(0,paid-(+e.a||0));
    var pr=price(x.o,x.k),st=x.k==="s"?sst(s.paid,pr):pst(s.paid,pr);
    if(st===undefined)delete s.pay;else s.pay=st;
    gsave();ksave();
  }
  function hrend(){
    var R=collect(),L=R.filter(function(r){return(r.x.s.name+" "+(r.x.o.name||"")+" "+(r.x.o.course||"")).toLowerCase().indexOf(hq)>-1});
    document.getElementById("hcn").textContent=R.length;
    if(hq!==hkey){hp=1;hkey=hq}
    var pages=Math.max(1,Math.ceil(L.length/HPS));if(hp>pages)hp=pages;
    var from=(hp-1)*HPS,P=L.slice(from,from+HPS);cur=P;
    hl.innerHTML=P.length?P.map(function(r,i){
      var s=r.x.s,k=r.x.k,o=r.x.o,crs=k==="g"?o.course:k==="k"?o.name:"Kursga biriktirilmagan",grp=k==="g"?o.name:"Guruhsiz";
      return'<div class="hr" style="animation-delay:'+(Math.min(i,10)*40)+'ms"><div class="hc1"><b>'+esc(fmtD(r.d))+'</b><span>'+(r.init?"dastlabki to‘lov":esc(r.t||"—"))+'</span></div>'
       +'<div class="hc2" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+'"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(crs+" · "+grp)+'</span></div></div>'
       +'<div class="hc3">+'+(+r.e.a||0)+' ming so‘m'+(r.e.m?'<small style="display:block;font-weight:600;color:var(--mut);font-size:11.5px">'+esc(mlabel(r.e.m))+' uchun</small>':'')+'</div><div class="hc4">№ '+pad(r.e.n)+'</div>'
       +'<div class="hc5"><button class="hbtn" data-a="chek" data-i="'+i+'">Chek</button><button class="hbtn red" data-a="del" data-i="'+i+'">O‘chirish</button></div></div>'}).join(""):'<div class="em" style="padding:50px 10px">To‘lovlar tarixi hozircha bo‘sh</div>';
    hpg.innerHTML=L.length>HPS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+HPS,L.length)+' / '+L.length+' ta to‘lov</span><div class="pgb"><button class="pgn" data-p="prev"'+(hp<=1?" disabled":"")+'>\u2039</button>'+nums(pages,hp).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===hp?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(hp>=pages?" disabled":"")+'>\u203a</button></div>':(L.length?'<span class="pgi">'+L.length+' ta to‘lov</span>':'');
  }
  function applyTab(){
    var d=ptab==="d";
    tabs.querySelectorAll(".ptb").forEach(function(b){b.classList.toggle("on",b.dataset.t===ptab)});
    pch.style.display=d?"":"none";plw.style.display=d?"":"none";ppg.style.display=d?"":"none";
    hw.style.display=d?"none":"";hpg.style.display=d?"none":"";
    hrend();
  }
  tabs.addEventListener("click",function(e){var b=e.target.closest(".ptb");if(b){ptab=b.dataset.t;applyTab()}});
  inp.addEventListener("input",function(e){hq=e.target.value.trim().toLowerCase();hrend()});
  hpg.addEventListener("click",function(e){var b=e.target.closest("button[data-p]");if(!b||b.disabled)return;var v=b.dataset.p;hp=v==="prev"?hp-1:v==="next"?hp+1:+v;hrend();hl.scrollTop=0});
  hl.addEventListener("click",function(ev){
    var b=ev.target.closest("button[data-a]");if(!b)return;var r=cur[+b.dataset.i];if(!r)return;
    if(b.dataset.a==="chek"){window.showChek(r.x,r.e);return}
    if(!b.classList.contains("conf")){b.classList.add("conf");b.textContent="Aniq o‘chiraymi?";setTimeout(function(){if(b.isConnected){b.classList.remove("conf");b.textContent="O‘chirish"}},3000);return}
    delPay(r);srend(false);tst("To‘lov o‘chirildi");
  });
  var _sr10=srend;srend=function(a){_sr10(a);if(app.classList.contains("v-p"))hrend()};
  var _v5=view;view=function(v){_v5(v);if(v==="p")applyTab()};
  var _sd11=sdOpen;
  sdOpen=function(k,id,i){
    _sd11(k,id,i);
    if(app.classList.contains("v-p"))return;
    document.querySelectorAll("#sdg .tli").forEach(function(t){t.insertAdjacentHTML("beforeend",'<button class="tdel" title="O‘chirish">×</button>')});
  };
  document.getElementById("sdg").addEventListener("click",function(ev){
    var d=ev.target.closest(".tdel");if(!d)return;ev.stopPropagation();
    if(!d.classList.contains("conf")){d.classList.add("conf");d.textContent="Aniq?";setTimeout(function(){if(d.isConnected){d.classList.remove("conf");d.textContent="×"}},3000);return}
    var t=d.closest(".tli"),r=sCur&&sref(sCur.k,sCur.o.id,sCur.i);if(!r)return;
    var h=r.s.hist||[],n=Array.prototype.indexOf.call(t.parentNode.children,t),e,init=false;
    if(n<h.length)e=h[h.length-1-n];else{init=true;e={a:Math.max(0,(+r.s.paid||0)-sumA(h)),d:r.s.date,init:true}}
    delPay({x:r,e:e,init:init});srend(false);sdOpen(r.k,r.o.id,r.i);tst("To‘lov o‘chirildi");
  },true);
  if(app.classList.contains("v-p"))applyTab();
})();
(function(){
  var pv=document.getElementById("pv"),tabs=pv.querySelector(".ptabs"),plw=pv.querySelector(".plw"),hw=document.getElementById("hlw"),ppg=document.getElementById("ppg");
  if(tabs)tabs.remove();
  var t1=document.createElement("div");t1.className="ptitle";t1.textContent="Qarzdorlik";
  var t2=document.createElement("div");t2.className="ptitle";t2.innerHTML='To‘lovlar tarixi <b id="hcn">0</b>';
  pv.insertBefore(t1,plw);
  pv.insertBefore(ppg,hw);
  pv.insertBefore(t2,hw);
  if(app.classList.contains("v-p"))srend(false);
})();
(function(){
  var qf="all",qs="",qp=1,QPS=8,qk="",wT=null;
  var qal=document.getElementById("qal"),qch=document.getElementById("qch"),qg=document.getElementById("qg"),qpg=document.getElementById("qpg");
  var wm=document.createElement("div");wm.className="md";wm.id="wm";
  wm.innerHTML='<div class="mb wcard"><div class="ah"><div class="aic" style="background:linear-gradient(135deg,#e5484d,#f97316)">!</div><div><h3>Ogohlantirish</h3><small id="wsub"></small></div></div><div class="tinfo" id="winfo"></div><label>Xabar matni<textarea id="wtx" rows="5"></textarea></label><div class="wlast" id="wlast"></div><div class="bt"><button id="wc">Bekor qilish</button><button id="wcp">Nusxalash</button><a class="wsms" id="wsms" href="#">SMS ochish</a><button class="add" id="wok">Yuborildi deb belgilash</button></div></div>';
  document.body.appendChild(wm);
  var wtx=document.getElementById("wtx");
  function now(){return{d:new Date().toISOString().slice(0,10),t:new Date().toTimeString().slice(0,5)}}
  function msg(x,d){var crs=x.k==="g"?x.o.course:x.k==="k"?x.o.name:"o‘quv";return"Hurmatli "+x.s.name+"! \""+crs+"\" uchun "+d+" ming so‘m qarzdorligingiz bor. Iltimos, to‘lovni amalga oshiring. Ferdinant o‘quv markazi."}
  function warnTxt(s){var w=s.warn||[];return w.length?"Ogohlantirilgan: "+w.length+" marta · oxirgi: "+fmtD(w[w.length-1].d)+" "+(w[w.length-1].t||""):"Hali ogohlantirilmagan"}
  function nums(N,c){if(N<=7){var a=[];for(var i=1;i<=N;i++)a.push(i);return a}
    var set={1:1};set[N]=1;set[c-1]=1;set[c]=1;set[c+1]=1;
    var ks=Object.keys(set).map(Number).filter(function(n){return n>=1&&n<=N}).sort(function(a,b){return a-b}),o=[];
    ks.forEach(function(n,i){if(i&&n-ks[i-1]>1)o.push("\u2026");o.push(n)});return o}
  function qrend(a){
    var A=sall().filter(function(x){return debtOf(x)>0}),tot=0,nw=0;
    A.forEach(function(x){tot+=debtOf(x);if(!(x.s.warn&&x.s.warn.length))nw++});
    if(A.length){
      qal.className="qal";
      qal.innerHTML='<span class="ii">'+ic("wr")+'</span><div><h3>Diqqat! '+A.length+' ta o‘quvchida qarzdorlik bor</h3><small>Jami qarz: '+tot+' ming so‘m · '+nw+' tasi hali ogohlantirilmagan</small></div><button class="qbulk" id="qbulk">Hammasiga ogohlantirish</button>';
    }else{
      qal.className="qal ok";
      qal.innerHTML='<span class="ii">'+ic("nt")+'</span><div><h3>Hammasi joyida!</h3><small>Hozircha qarzdor o‘quvchi yo‘q</small></div>';
    }
    var cn={all:A.length,nw:nw,w:A.length-nw};
    qch.innerHTML=[["all","Hammasi"],["nw","Ogohlantirilmagan"],["w","Ogohlantirilgan"]].map(function(c){return'<button class="ch'+(qf===c[0]?" on":"")+'" data-f="'+c[0]+'">'+c[1]+'<b>'+cn[c[0]]+'</b></button>'}).join("");
    var L=A.filter(function(x){var w=x.s.warn&&x.s.warn.length;return(qf==="all"||(qf==="nw"&&!w)||(qf==="w"&&w))&&(x.s.name+" "+(x.s.phone||"")+" "+(x.o.name||"")+" "+(x.o.course||"")).toLowerCase().indexOf(qs)>-1});
    L.sort(function(x,y){return debtOf(y)-debtOf(x)});
    var key=qf+"|"+qs;if(key!==qk){qp=1;qk=key}
    var pages=Math.max(1,Math.ceil(L.length/QPS));if(qp>pages)qp=pages;
    var from=(qp-1)*QPS,P=L.slice(from,from+QPS);
    qg.innerHTML=P.length?P.map(function(x,i){
      var s=x.s,d=debtOf(x),pr=price(x.o,x.k),pct=pr?Math.min(100,Math.round((pr-d)/pr*100)):0,w=s.warn&&s.warn.length,
          crs=x.k==="g"?x.o.course:x.k==="k"?x.o.name:"Kursga biriktirilmagan",grp=x.k==="g"?x.o.name:"Guruhsiz",at='data-k="'+x.k+'" data-id="'+x.o.id+'" data-i="'+x.i+'"';
      return'<div class="qc'+(w?"":" nw")+'" style="--t:'+COL[(s.name.charCodeAt(0)||0)%6]+';'+(a?'animation-delay:'+(Math.min(i,8)*60)+'ms':'animation:none')+'"><div class="sh"><i class="sa">'+esc(s.name.charAt(0).toUpperCase())+'</i><div class="sn"><b>'+esc(s.name)+'</b><span>'+esc(s.phone||"Telefon yo‘q")+'</span></div></div>'
       +'<div class="sm2">'+esc(crs+" · "+grp)+'</div>'
       +'<div class="qd"><div><small>Qarzdorlik</small><b>'+d+' ming so‘m</b></div><small>Narxi: '+pr+' ming</small></div>'
       +'<div class="bar"><i style="width:'+pct+'%"></i></div>'
       +'<div class="qw'+(w?" w":"")+'"><i></i>'+esc(warnTxt(s))+'</div>'
       +'<div class="qa"><button class="pay" data-a="pay" '+at+'>+ To‘lov</button><button class="wrn" data-a="warn" '+at+'>Ogohlantirish</button></div>'
       +'<div class="qa3"><button data-a="edit" '+at+'>Tahrirlash</button><button data-a="mv" '+at+'>Ko‘chirish</button><button class="red" data-a="del" '+at+'>O‘chirish</button></div></div>'}).join(""):'<div class="em">'+(A.length?"Hech narsa topilmadi":"Qarzdor o‘quvchi yo‘q \ud83c\udf89")+'</div>';
    qpg.innerHTML=L.length>QPS?'<span class="pgi">'+(from+1)+'\u2013'+Math.min(from+QPS,L.length)+' / '+L.length+' o‘quvchi</span><div class="pgb"><button class="pgn" data-p="prev"'+(qp<=1?" disabled":"")+'>\u2039</button>'+nums(pages,qp).map(function(n){return n==="\u2026"?'<span class="pgd">\u2026</span>':'<button class="pgn'+(n===qp?" on":"")+'" data-p="'+n+'">'+n+'</button>'}).join("")+'<button class="pgn" data-p="next"'+(qp>=pages?" disabled":"")+'>\u203a</button></div>':'';
  }
  function wOpen(r){
    wT=r;var s=r.s,d=debtOf(r),x=r;
    document.getElementById("wsub").textContent=s.name;
    document.getElementById("winfo").innerHTML="Qarzdorlik: <b>"+d+" ming so‘m</b><br>Telefon: <b>"+esc(s.phone||"kiritilmagan")+"</b>";
    wtx.value=msg(x,d);document.getElementById("wlast").textContent=warnTxt(s);
    wsms();wm.classList.add("on");
  }
  function wsms(){var ph=(wT&&wT.s.phone||"").replace(/[^+\d]/g,"");document.getElementById("wsms").href="sms:"+ph+"?&body="+encodeURIComponent(wtx.value)}
  function wClose(){wm.classList.remove("on");wT=null}
  function mark(r){var s=r.s;(s.warn=s.warn||[]).push(now());}
  wtx.addEventListener("input",wsms);
  document.getElementById("wc").addEventListener("click",wClose);
  wm.addEventListener("click",function(e){if(e.target===wm)wClose()});
  document.addEventListener("keydown",function(e){if(e.key==="Escape"&&wm.classList.contains("on")){wClose();e.stopImmediatePropagation()}},true);
  document.getElementById("wcp").addEventListener("click",function(){copyTxt(wtx.value).then(function(ok){tst(ok?"Xabar nusxalandi":"Nusxalab bo‘lmadi")})});
  document.getElementById("wok").addEventListener("click",function(){
    if(!wT)return;var r=wT;mark(r);gsave();ksave();wClose();srend(false);tst(r.s.name+" ogohlantirildi");
  });
  qch.addEventListener("click",function(e){var b=e.target.closest(".ch");if(b){qf=b.dataset.f;qrend(false)}});
  document.getElementById("qq").addEventListener("input",function(e){qs=e.target.value.trim().toLowerCase();qrend(false)});
  qpg.addEventListener("click",function(e){var b=e.target.closest("button[data-p]");if(!b||b.disabled)return;var v=b.dataset.p;qp=v==="prev"?qp-1:v==="next"?qp+1:+v;qrend(false);qg.scrollTop=0});
  qal.addEventListener("click",function(e){
    var b=e.target.closest("#qbulk");if(!b)return;
    if(!b.classList.contains("conf")){b.classList.add("conf");b.textContent="Aniq? Hammasiga yuboriladi";setTimeout(function(){if(b.isConnected){b.classList.remove("conf");b.textContent="Hammasiga ogohlantirish"}},3000);return}
    var A=sall().filter(function(x){return debtOf(x)>0}),txt=A.map(function(x){return(x.s.phone?x.s.phone+" — ":"")+msg(x,debtOf(x))}).join("\n\n");
    A.forEach(mark);gsave();ksave();srend(false);
    copyTxt(txt).then(function(ok){tst(A.length+" ta o‘quvchi ogohlantirildi"+(ok?", xabarlar nusxalandi":""))});
  });
  qg.addEventListener("click",function(ev){
    var b=ev.target.closest("button[data-a]");if(!b)return;
    var k=b.dataset.k,id=+b.dataset.id,i=+b.dataset.i,r=sref(k,id,i);if(!r)return;
    var a=b.dataset.a;
    if(a==="pay"){sCur=r;trOpen("pay");return}
    if(a==="mv"){sCur=r;trOpen("mv");return}
    if(a==="edit"){sEditOpen(k,id,i);return}
    if(a==="warn"){wOpen(r);return}
    if(a==="del"){
      if(!b.classList.contains("conf")){b.classList.add("conf");b.textContent="Aniqmi?";setTimeout(function(){if(b.isConnected){b.classList.remove("conf");b.textContent="O‘chirish"}},3000);return}
      var s=r.o.st.splice(r.i,1)[0];r.o.n=r.o.st.length;gsave();ksave();srend(false);tst((s?s.name:"O‘quvchi")+" o‘chirildi");
    }
  });
  var _sr12=srend;srend=function(a){_sr12(a);if(app.classList.contains("v-q"))qrend(false)};
  var _sd13=sdOpen;sdOpen=function(k,id,i){if(app.classList.contains("v-q"))return;_sd13(k,id,i)};
  var _v6=view;
  view=function(v){
    if(v==="q"){
      app.classList.remove("v-g","v-k","v-s","v-p");app.classList.add("v-q");
      document.querySelectorAll(".nv[data-v]").forEach(function(b){b.classList.toggle("on",b.dataset.v==="q")});
      tt.textContent="Qarzdorlar";ts.textContent="Ferdinant CRM · qarzdor o‘quvchilar va ogohlantirish";
      qrend(true);try{localStorage.setItem("fv","q")}catch(e){}return}
    app.classList.remove("v-q");_v6(v)};
  var sv=null;try{sv=localStorage.getItem("fv")}catch(e){}
  if(sv==="q")view("q");
})();
(function(){
  var wm=document.createElement("div");wm.className="md";wm.id="wm2";
  wm.innerHTML='<div class="mb wcard2"><div class="ah"><div class="aic" style="background:linear-gradient(135deg,#e5484d,#f97316)">!</div><div><h3>Ogohlantirish</h3><small id="w2sub"></small></div></div><div class="wseg" id="w2seg"></div><div class="wlist" id="w2list"></div><label>Xabar matni<textarea id="w2tx" rows="6"></textarea></label><div class="bt"><button id="w2c">Bekor qilish</button><button id="w2cp">Nusxalash</button><a class="wsms" id="w2sms" href="#">SMS ochish</a><button class="add" id="w2ok">Yuborildi deb belgilash</button></div></div>';
  document.body.appendChild(wm);
  var seg=document.getElementById("w2seg"),lst=document.getElementById("w2list"),tx=document.getElementById("w2tx"),sms=document.getElementById("w2sms"),sub=document.getElementById("w2sub");
  var W=null,scope="s",rec=[];
  function msg(x,d){var crs=x.k==="g"?x.o.course:x.k==="k"?x.o.name:"o‘quv";return"Hurmatli "+x.s.name+"! \""+crs+"\" uchun "+d+" ming so‘m qarzdorligingiz bor. Iltimos, to‘lovni amalga oshiring. Ferdinant o‘quv markazi."}
  function debtors(){return sall().filter(function(x){return debtOf(x)>0})}
  function calc(){
    var A=debtors();
    if(scope==="all")rec=A;
    else if(scope==="g")rec=A.filter(function(x){return x.k===W.k&&x.k!=="s"&&x.o===W.o});
    else rec=[W];
    return A;
  }
  function smsHref(){
    if(rec.length!==1){sms.style.display="none";return}
    sms.style.display="";var ph=(rec[0].s.phone||"").replace(/[^+\d]/g,"");sms.href="sms:"+ph+"?&body="+encodeURIComponent(tx.value);
  }
  function draw(){
    var A=calc(),grpN=A.filter(function(x){return x.k===W.k&&x.k!=="s"&&x.o===W.o}).length,gl=W.k==="k"?"Kurs":"Guruh";
    seg.innerHTML='<button data-sc="s" class="'+(scope==="s"?"on":"")+'">O‘quvchi<b>1</b></button><button data-sc="g" class="'+(scope==="g"?"on":"")+'"'+(W.k==="s"?" disabled":"")+'>'+gl+'<b>'+(W.k==="s"?0:grpN)+'</b></button><button data-sc="all" class="'+(scope==="all"?"on":"")+'">Hammasi<b>'+A.length+'</b></button>';
    sub.textContent=scope==="s"?W.s.name:scope==="g"?(gl+": "+W.o.name):"Barcha qarzdor o‘quvchilar";
    lst.innerHTML=rec.map(function(x){var g=x.k==="g"?x.o.name:x.k==="k"?x.o.name:"Guruhsiz";return'<div class="wl" style="--t:'+COL[(x.s.name.charCodeAt(0)||0)%6]+'"><i>'+esc(x.s.name.charAt(0).toUpperCase())+'</i><div><b>'+esc(x.s.name)+'</b><small>'+esc(g)+' · '+esc(x.s.phone||"telefon yo‘q")+'</small></div><em>'+debtOf(x)+' ming</em></div>'}).join("")||'<div class="tl-empty">Qarzdor topilmadi</div>';
    tx.value=rec.length===1?msg(rec[0],debtOf(rec[0])):rec.map(function(x){return(x.s.phone?x.s.phone+" — ":"")+msg(x,debtOf(x))}).join("\n\n");
    smsHref();
  }
  function open(r,sc){W=r;scope=sc||"s";draw();wm.classList.add("on")}
  function close(){wm.classList.remove("on");W=null}
  seg.addEventListener("click",function(e){var b=e.target.closest("button[data-sc]");if(!b||b.disabled)return;scope=b.dataset.sc;draw()});
  tx.addEventListener("input",smsHref);
  document.getElementById("w2c").addEventListener("click",close);
  wm.addEventListener("click",function(e){if(e.target===wm)close()});
  document.addEventListener("keydown",function(e){if(e.key==="Escape"&&wm.classList.contains("on")){close();e.stopImmediatePropagation()}},true);
  document.getElementById("w2cp").addEventListener("click",function(){copyTxt(tx.value).then(function(ok){tst(ok?"Xabar nusxalandi":"Nusxalab bo‘lmadi")})});
  document.getElementById("w2ok").addEventListener("click",function(){
    if(!rec.length)return;var n=new Date(),w={d:n.toISOString().slice(0,10),t:n.toTimeString().slice(0,5)};
    rec.forEach(function(x){(x.s.warn=x.s.warn||[]).push({d:w.d,t:w.t})});
    var c=rec.length;gsave();ksave();close();srend(false);tst(c+" ta o‘quvchi ogohlantirildi");
  });
  document.getElementById("qg").addEventListener("click",function(ev){
    var b=ev.target.closest('button[data-a="warn"]');if(!b)return;ev.stopPropagation();
    var r=sref(b.dataset.k,+b.dataset.id,+b.dataset.i);if(r)open(r,"s");
  },true);
  document.getElementById("qal").addEventListener("click",function(ev){
    var b=ev.target.closest("#qbulk");if(!b)return;ev.stopPropagation();
    var A=debtors();if(A.length)open(A[0],"all");
  },true);
})();
(function(){
  var done=null;try{done=localStorage.getItem("fs10")}catch(e){}
  if(done||!G.length)return;
  var t0=Date.now();function dt(n){return new Date(t0-n*86400000).toISOString().slice(0,10)}
  var P=[["Aziz Karimov",0,450,"+998 90 123 45 67","+998 90 765 43 21",17,3],["Malika Yusupova",0,200,"+998 91 234 56 78","+998 91 876 54 32",16,6],["Jasur Toshmatov",1,0,"+998 93 345 67 89","+998 93 987 65 43",19,9],["Dilnoza Rahimova",1,300,"+998 94 456 78 90","+998 94 098 76 54",21,12],["Sardor Aliyev",2,0,"+998 95 567 89 01","+998 95 109 87 65",15,5],["Nilufar Saidova",3,250,"+998 97 678 90 12","+998 97 210 98 76",18,14],["Bekzod Rahimov",3,0,"+998 99 789 01 23","+998 99 321 09 87",20,18],["Madina Qodirova",4,400,"+998 88 890 12 34","+998 88 432 10 98",22,2],["Otabek Nazarov",5,100,"+998 90 901 23 45","+998 90 543 21 09",14,8],["Zarina Abdullayeva",5,0,"+998 91 012 34 56","+998 91 654 32 10",16,20]];
  P.forEach(function(p){
    var g=G[Math.min(p[1],G.length-1)],pr=price(g,"g");g.st=g.st||[];
    var s={name:p[0],phone:p[3],parent:p[4],age:String(p[5]),note:"",paid:p[2],date:dt(p[6]),pay:pst(p[2],pr)};
    if(p[2]>0)s.hist=[{a:p[2],d:dt(p[6]),t:"10:30"}];
    g.st.push(s);g.n=g.st.length;
  });
  gsave();try{localStorage.setItem("fs10","1")}catch(e){}
  try{if(app.classList.contains("v-g"))rend(false);if(app.classList.contains("v-k"))krend(false);srend(false)}catch(e){}
})();
(function(){
  var qg=document.getElementById("qg"),par=qg.parentNode;
  var w=document.createElement("div");w.className="qtw";
  var h=document.createElement("div");h.className="qth";
  h.innerHTML='<span>O‘quvchi</span><span>Kurs / guruh</span><span>Qarzdorlik</span><span>Ogohlantirish</span><span style="grid-column:5/7">Amallar</span>';
  par.insertBefore(w,qg);w.appendChild(h);w.appendChild(qg);
})();
(function(){
  var side=document.querySelector(".side");
  side.querySelectorAll(".nv[data-v]").forEach(function(b){b.replaceWith(b.cloneNode(true))});
  side.addEventListener("click",function(e){
    var b=e.target.closest(".nv[data-v]");if(!b)return;
    try{view(b.dataset.v)}catch(err){tst("Bo‘limni ochishda xatolik: "+(err&&err.message?err.message:err))}
  });
  var sv=null;try{sv=localStorage.getItem("fv")}catch(e){}
  var once=null;try{once=localStorage.getItem("fvr1")}catch(e){}
  if(!once){try{localStorage.setItem("fvr1","1")}catch(e){}view("d")}
  else if(!sv||sv==="d")view("d");
})();
(function(){
  var D=null,list=[];
  var MN=["Yan","Fev","Mar","Apr","May","Iyn","Iyl","Avg","Sen","Okt","Noy","Dek"];
  function sumA(a){return a.reduce(function(t,x){return t+(+x.a||0)},0)}
  function cat(x){var d=debtOf(x),s=x.s;if(d>0||(d===null&&s.pay==="debt"))return"debt";if(s.pay==="part")return"part";if(s.pay==="paid"||d===0||+s.paid>0)return"paid";return"nu"}
  function mkey(d){return String(d||"").slice(0,7)}
  function compute(){
    var A=sall(),now=new Date(),ym=now.getFullYear()+"-"+String(now.getMonth()+1).padStart(2,"0");
    var months=[],vals=[];
    for(var i=11;i>=0;i--){var d=new Date(now.getFullYear(),now.getMonth()-i,1);months.push({k:d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0"),l:MN[d.getMonth()]});vals.push(0)}
    var tp=0,td=0,nd=0,paidN=0,partN=0,warnN=0,new30=0,pays=[],lim=new Date(now.getTime()-30*86400000).toISOString().slice(0,10);
    A.forEach(function(x){
      var s=x.s,h=s.hist||[],base=Math.max(0,(+s.paid||0)-sumA(h)),dd=debtOf(x),c=cat(x);
      tp+=(+s.paid||0);if(dd>0){td+=dd;nd++}
      if(c==="paid")paidN++;if(c==="part")partN++;
      if(s.warn&&s.warn.length)warnN++;
      if(s.date&&s.date>=lim)new30++;
      h.forEach(function(e){pays.push({x:x,e:e,d:e.d||s.date||"",t:e.t||""})});
      if(base>0)pays.push({x:x,e:{a:base,d:s.date,init:true,n:s.n0},d:s.date||"",t:""});
    });
    var mSum=0;
    pays.forEach(function(p){var k=mkey(p.d);months.forEach(function(m,i){if(m.k===k)vals[i]+=(+p.e.a||0)});if(k===ym)mSum+=(+p.e.a||0)});
    pays.sort(function(a,b){var ka=a.d+" "+(a.t||"00:00"),kb=b.d+" "+(b.t||"00:00");return ka<kb?1:ka>kb?-1:0});
    D={A:A,N:A.length,tp:tp,td:td,nd:nd,paidN:paidN,partN:partN,debtN:nd,warnN:warnN,new30:new30,months:months,vals:vals,mSum:mSum,pays:pays};
  }
  function money(v){return v>=1000?{n:Math.round(v/10)/100,d:2,u:"mln so‘m"}:{n:v,d:0,u:"ming so‘m"}}
  function dbPrep(){
    compute();
    var ks=document.querySelectorAll(".kpis .k");
    function setK(k,n,d,u,txt){if(!k)return;var sp=k.querySelector("span[data-n]"),em=k.querySelector("em.u"),dl=k.querySelector(".d");
      if(sp){sp.dataset.n=n;sp.dataset.d=d;sp.textContent=fmt(n,d)}if(em&&u)em.textContent=u;if(dl&&txt)dl.textContent=txt}
    var m1=money(D.tp),m2=money(D.td);
    setK(ks[0],m1.n,m1.d,m1.u,"Bu oy: "+D.mSum+" ming so‘m");
    setK(ks[1],D.new30,0,null,"Jami: "+D.N+" ta o‘quvchi");
    setK(ks[2],m2.n,m2.d,m2.u,D.nd+" ta o‘quvchida qarz");
  }
  function dbRest(){
    var ch=document.querySelector(".chart"),ln=document.getElementById("line"),ar=document.getElementById("area"),mo=document.getElementById("mo");
    var mx=Math.max.apply(null,D.vals)*1.08||1,pt=D.vals.map(function(v,i){return[i*600/11,200-(v/mx)*190]});
    var path=pt.map(function(p,i){return(i?"L":"M")+p[0].toFixed(1)+" "+p[1].toFixed(1)}).join(" ");
    ln.setAttribute("d",path);ar.setAttribute("d",path+" L600 200 L0 200 Z");
    mo.innerHTML=D.months.map(function(m){return"<span>"+m.l+"</span>"}).join("");
    ch.querySelectorAll(".dot").forEach(function(e){e.remove()});
    pt.forEach(function(p,i){var el=document.createElement("div");el.className="dot"+(i===pt.length-1?" last":"");el.style.left=(p[0]/6)+"%";el.style.top=(p[1]/2)+"%";el.style.animationDelay=(0.3+i*0.16)+"s";el.title=D.months[i].l+": "+D.vals[i]+" ming so‘m";ch.appendChild(el)});
    ln.style.transition="none";ln.style.strokeDashoffset="1";ar.style.transition="none";ar.style.opacity="0";
    void ln.getBoundingClientRect();
    ln.style.transition="stroke-dashoffset 2s ease";ar.style.transition="opacity 1s 1.2s";
    requestAnimationFrame(function(){ln.style.strokeDashoffset="0";ar.style.opacity="1"});
    var h1=document.querySelector(".r1 .p:nth-child(1) h2"),h2=document.querySelector(".r1 .p:nth-child(2) h2"),h3=document.querySelector(".r2 .p h2");
    if(h1)h1.innerHTML='\ud83d\udcc8 Oylik daromad <span>so‘nggi 12 oy, ming so‘m</span>';
    if(h2)h2.innerHTML='\ud83e\uddf2 O‘quvchilar holati <span>jami '+D.N+' ta</span>';
    if(h3)h3.innerHTML='\u26a1 So‘nggi to‘lovlar <span>oxirgi 8 ta</span>';
    var N=D.N||1,fs=[["O‘quvchilar jami",D.N],["To‘lov qilgan",D.paidN],["Qisman to‘lagan",D.partN],["Qarzdor",D.debtN],["Ogohlantirilgan",D.warnN]];
    var fn=document.getElementById("fn");
    fn.innerHTML=fs.map(function(f){return'<div class="st"><span>'+f[0]+'</span><b data-n="'+f[1]+'">0</b><div class="bar"><i data-w="'+Math.round(f[1]/N*100)+'"></i></div></div>'}).join("");
    requestAnimationFrame(function(){fn.querySelectorAll("[data-n]").forEach(function(el){count(el,+el.dataset.n,0,1200)});fn.querySelectorAll("[data-w]").forEach(function(el){el.style.width=el.dataset.w+"%"})});
    var tb=document.getElementById("tb"),th=tb.parentNode.querySelector("thead tr");
    if(th)th.innerHTML="<th>O‘quvchi</th><th>Kurs</th><th>Sana</th><th>Summa, ming</th>";
    list=D.pays.slice(0,8);
    tb.innerHTML=list.length?list.map(function(p,i){var s=p.x.s,k=p.x.k,o=p.x.o,crs=k==="g"?o.course:k==="k"?o.name:"Kursga biriktirilmagan";
      return'<tr data-i="'+i+'" style="cursor:pointer"><td>'+esc(s.name)+'</td><td><span class="tag">'+esc(crs)+'</span></td><td>'+esc(fmtD(p.d))+'</td><td>+'+(+p.e.a||0)+'</td></tr>'}).join(""):'<tr><td colspan="4" style="text-align:center;color:var(--mut);padding:26px">Hali to‘lov qabul qilinmagan</td></tr>';
  }
  document.getElementById("tb").addEventListener("click",function(e){var tr=e.target.closest("tr[data-i]");if(!tr)return;var p=list[+tr.dataset.i];if(p&&window.showChek)window.showChek(p.x,p.e)});
  var _v7=view;
  view=function(v){if(v==="d")dbPrep();_v7(v);if(v==="d")dbRest()};
  var dash=["v-g","v-k","v-s","v-p","v-q"].every(function(c){return!app.classList.contains(c)});
  if(dash)view("d");
})();
var MFULL=["Yanvar","Fevral","Mart","Aprel","May","Iyun","Iyul","Avgust","Sentabr","Oktabr","Noyabr","Dekabr"];
function mlabel(k){var p=String(k).split("-");return p.length===2?MFULL[(+p[1])-1]:String(k)}
(function(){
  var tw2=document.getElementById("tw2"),tinfo=document.getElementById("tinfo");
  var tw3=document.createElement("label");tw3.id="tw3";tw3.style.display="none";tw3.innerHTML='Qaysi oy uchun<select id="t3"></select>';
  tw2.insertAdjacentElement("afterend",tw3);
  var tf=document.createElement("button");tf.type="button";tf.className="tfull";tf.id="tfull";tf.style.display="none";
  tinfo.insertAdjacentElement("afterend",tf);
  var t3=document.getElementById("t3");
  tf.addEventListener("click",function(){t2.value=tf.dataset.v;t2.focus()});
  var _to2=trOpen;
  trOpen=function(mode){
    _to2(mode);
    var pay=mode==="pay";tw3.style.display=pay?"grid":"none";tf.style.display="none";
    if(!pay)return;
    var now=new Date(),h="";
    for(var i=-5;i<=6;i++){var d=new Date(now.getFullYear(),now.getMonth()+i,1),k=d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0");h+='<option value="'+k+'"'+(i===0?" selected":"")+'>'+mlabel(k)+'</option>'}
    t3.innerHTML=h;
    var dd=tR?debtOf(tR):null;
    if(dd>0){tf.style.display="";tf.dataset.v=dd;tf.textContent="To‘liq qarzni kiritish ("+dd+" ming so‘m)"}
  };
  function nextChek2(){var n=1000;try{n=(+localStorage.getItem("fck")||1000)+1;localStorage.setItem("fck",String(n))}catch(e){n=Math.floor(Date.now()/1000)%1000000}return n}
  var b=document.getElementById("trs"),nb=b.cloneNode(true);b.parentNode.replaceChild(nb,b);
  nb.addEventListener("click",function(){
    var r=tR;if(!r||!sref(r.k,r.o.id,r.i)){trClose();return}
    if(tMode==="mv"){
      var v=t1.value;if(!v){tst("Ko‘chirish uchun boshqa guruh yoki kurs yo‘q");return}
      var pv=v.split(":"),o2=(pv[0]==="g"?G:K).filter(function(x){return x.id===+pv[1]})[0];if(!o2)return;
      o2.st=o2.st||[];
      var s=r.o.st.splice(r.i,1)[0];r.o.n=r.o.st.length;
      if(s.paid!==undefined&&s.paid!=="")s.pay=pst(s.paid,price(o2,pv[0]));
      o2.st.push(s);o2.n=o2.st.length;
      gsave();ksave();trClose();sdClose();srend(false);
      sdOpen(pv[0],o2.id,o2.st.length-1);tst(s.name+" ko‘chirildi: "+o2.name);
    }else{
      var a=+t2.value;if(!(a>0)){t2.focus();return}
      var st=r.s,pr=price(r.o,r.k),base=(st.paid!==undefined&&st.paid!=="")?(+st.paid||0):(st.pay==="paid"?pr:0);
      st.paid=base+a;st.pay=pst(st.paid,pr);
      var nw=new Date(),en={a:a,d:nw.toISOString().slice(0,10),t:nw.toTimeString().slice(0,5),n:nextChek2(),m:t3.value};
      (st.hist=st.hist||[]).push(en);
      gsave();ksave();trClose();srend(false);sdOpen(r.k,r.o.id,r.i);
      tst(st.name+": "+a+" ming so‘m ("+mlabel(en.m)+") to‘lov qabul qilindi");
      var r2=sref(r.k,r.o.id,r.i);if(r2&&window.showChek)window.showChek(r2,en);
    }
  });
})();
</script>


</body>
</html>
