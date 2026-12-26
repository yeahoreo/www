<script>
	import { onMount } from 'svelte';
	import { sky } from '$lib/sky.svelte.js';
	import { settings } from '$lib/settings.svelte.js';
	import { sfx } from '$lib/audio.js';

	// zoom: 0..1, how far the system has opened (the sky leans in a little as it does)
	let { zoom = 0 } = $props();

	let canvas;

	onMount(() => {
		const ctx = canvas.getContext('2d');
		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		const css = getComputedStyle(document.documentElement);
		const tok = (name) => css.getPropertyValue(name).trim();
		const C = {
			soft: tok('--ink-soft'),
			strong: tok('--ink-strong'),
			muted: tok('--ink-muted'),
			cream: tok('--accent-cream'),
			sky: tok('--accent-sky'),
			clay: tok('--accent-clay'),
			bg: tok('--surface-0')
		};

		let W = 0;
		let H = 0;
		let dpr = 1;
		let neb = null; // pre-drawn nebula + far planets
		const PAD = 40;

		// ---------- deterministic randomness + value noise ----------
		const rng = (seed) => () => {
			seed = (seed + 0x6d2b79f5) | 0;
			let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
			t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
			return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
		};
		const hash = (i, j, s) => {
			let h = (Math.imul(i, 374761393) + Math.imul(j, 668265263) + Math.imul(s, 2147483647)) | 0;
			h = Math.imul(h ^ (h >>> 13), 1274126177);
			return ((h ^ (h >>> 16)) >>> 0) / 4294967296;
		};
		const vnoise = (x, y, s) => {
			const xi = Math.floor(x);
			const yi = Math.floor(y);
			const xf = x - xi;
			const yf = y - yi;
			const u = xf * xf * (3 - 2 * xf);
			const v = yf * yf * (3 - 2 * yf);
			const a = hash(xi, yi, s);
			const b = hash(xi + 1, yi, s);
			const c = hash(xi, yi + 1, s);
			const d = hash(xi + 1, yi + 1, s);
			return a + (b - a) * u + (c - a) * v + (a - b - c + d) * u * v;
		};
		const fbm = (x, y, s) => vnoise(x, y, s) * 0.55 + vnoise(x * 2, y * 2, s + 1) * 0.3 + vnoise(x * 4, y * 4, s + 2) * 0.15;
		const wrap = (v, m) => ((v % m) + m) % m;
		const smooth = (a, b, x) => {
			const t = Math.min(1, Math.max(0, (x - a) / (b - a)));
			return t * t * (3 - 2 * t);
		};

		// ---------- stars: three depths ----------
		function layer(count, seed, rMin, rMax, depth, lean, cam) {
			const r = rng(seed);
			return {
				depth,
				lean,
				cam,
				stars: Array.from({ length: count }, () => ({
					x: r(),
					y: r(),
					r: rMin + r() * (rMax - rMin),
					a: 0.18 + r() * 0.5,
					tw: r() < 0.25 ? 0.5 + r() * 1.2 : 0,
					ph: r() * 6.28
				}))
			};
		}
		const layers = [layer(120, 7, 0.5, 0.95, 5, 0.06, 0.05), layer(60, 21, 0.8, 1.35, 14, 0.12, 0.13), layer(26, 33, 1.2, 2, 28, 0.2, 0.28)];

		// ---------- the nebula: halftone dots, plus faint outlined far-away planets ----------
		function buildNebula() {
			const nw = W + PAD * 2 + 80;
			const nh = H + PAD * 2 + 80;
			neb = document.createElement('canvas');
			neb.width = nw * dpr;
			neb.height = nh * dpr;
			const g = neb.getContext('2d');
			g.setTransform(dpr, 0, 0, dpr, 0, 0);

			const step = 9;
			const scale = Math.max(nw, nh) / 2.4;
			for (let y = 0; y < nh; y += step) {
				for (let x = 0; x < nw; x += step) {
					const n = fbm(x / scale + 3.1, y / scale + 7.7, 11);
					const level = smooth(0.5, 0.74, n);
					if (level < 0.12) continue;
					const region = vnoise(x / (scale * 1.6), y / (scale * 1.6), 5);
					g.fillStyle = region < 0.38 ? C.sky : region < 0.64 ? C.cream : C.clay;
					g.globalAlpha = 0.04 + level * 0.15;
					g.beginPath();
					g.arc(x + ((y / step) % 2) * (step / 2), y, 0.5 + level * 1.9, 0, 6.283);
					g.fill();
				}
			}

			// hairline planets in the far distance, drawn like the orbits
			g.globalAlpha = 0.34;
			g.strokeStyle = C.muted;
			g.lineWidth = 1.1;
			const ox = PAD + 40;
			const m = Math.min(W, H);
			const pr = m * 0.15;
			const pcx = ox + W * 0.13;
			const pcy = ox + H * 0.8;
			g.beginPath();
			g.arc(pcx, pcy, pr, 0, 6.283);
			g.stroke();
			for (const f of [-0.35, 0.05, 0.42]) {
				const yy = pcy + pr * f;
				const half = Math.sqrt(Math.max(0, pr * pr - (pr * f) ** 2));
				g.beginPath();
				g.moveTo(pcx - half, yy);
				g.lineTo(pcx + half, yy);
				g.stroke();
			}
			g.beginPath();
			g.ellipse(pcx, pcy, pr * 2, pr * 0.42, -0.32, 0, 6.283);
			g.stroke();

			const mx = ox + W * 0.88;
			const my = ox + H * 0.17;
			const mr = m * 0.045;
			g.beginPath();
			g.arc(mx, my, mr, 0, 6.283);
			g.stroke();
			g.beginPath();
			g.arc(mx + mr * 0.35, my - mr * 0.1, mr * 0.78, -1.5, 1.5);
			g.stroke();
			g.globalAlpha = 1;
		}

		// ---------- the galaxy: four spiral arms of dots around a dense core ----------
		const GPHI = -2.73; // turns the arms so one passes through the home system
		const gdots = (() => {
			const r = rng(91);
			const out = [];
			for (let a = 0; a < 4; a++) {
				for (let i = 0; i < 340; i++) {
					out.push({ a, t: Math.pow(r(), 0.8), jt: (r() - 0.5) * 0.45, jr: (r() - 0.5) * 0.07, s: 0.6 + r() * 1.2, o: 0.28 + r() * 0.6, c: r() < 0.12 ? 2 : r() < 0.5 ? 0 : 1 });
				}
			}
			for (let i = 0; i < 320; i++) out.push({ bulge: true, rr: Math.abs(r() + r() + r() - 1.5) * 0.09, th: r() * 6.283, s: 0.6 + r() * 1.2, o: 0.3 + r() * 0.6, c: 0 });
			return out;
		})();

		function galaxy(t, ga) {
			const R = sky.galScale;
			const gx = sky.galX;
			const gy = sky.galY;
			for (const d of gdots) {
				let x;
				let y;
				if (d.bulge) {
					x = gx + Math.cos(d.th + t * 0.01) * d.rr * R;
					y = gy + Math.sin(d.th + t * 0.01) * d.rr * R;
				} else {
					const th = GPHI + (d.a * Math.PI) / 2 + 2.6 * Math.log(1 + 4 * d.t) + d.jt + t * 0.002 * (1.1 - d.t);
					const rr = (0.08 + 0.92 * d.t + d.jr) * R;
					x = gx + Math.cos(th) * rr;
					y = gy + Math.sin(th) * rr;
				}
				if (x < -4 || y < -4 || x > W + 4 || y > H + 4) continue;
				ctx.globalAlpha = ga * d.o;
				ctx.fillStyle = d.c === 2 ? C.clay : d.c === 1 ? C.sky : C.cream;
				ctx.beginPath();
				ctx.arc(x, y, d.s, 0, 6.283);
				ctx.fill();
			}
			ctx.globalAlpha = 1;
		}

		// ---------- comets: they live in the space around the system, so zooming and drifting
		// move them like everything else ----------
		let comet = null;
		let nextComet = 2;
		const view = () => ({
			ox: sky.originOn ? sky.originX : W / 2,
			oy: sky.originOn ? sky.originY : H / 2,
			z: sky.originOn ? sky.zlevel : 1
		});
		function cometFrame(dt) {
			nextComet -= dt;
			const { ox: vx0, oy: vy0, z } = view();
			if (!comet && nextComet <= 0) {
				const left = Math.random() < 0.5;
				const sp = 46 + Math.random() * 36;
				const ang = (left ? 0.12 : Math.PI - 0.12) + (Math.random() - 0.5) * 0.45;
				// enters from the edge of what is on screen now, then stays put in space
				const sx0 = left ? -40 : W + 40;
				const sy0 = H * (0.1 + Math.random() * 0.6);
				comet = { x: (sx0 - vx0) / z, y: (sy0 - vy0) / z, vx: (Math.cos(ang) * sp) / z, vy: (Math.sin(ang) * sp) / z, age: 0 };
				nextComet = 12 + Math.random() * 14;
			}
			if (!comet) return;
			comet.age += dt;
			comet.x += comet.vx * dt;
			comet.y += comet.vy * dt;
			const len = Math.hypot(comet.vx, comet.vy);
			const ux = comet.vx / len;
			const uy = comet.vy / len;
			const cxp = vx0 + comet.x * z;
			const cyp = vy0 + comet.y * z;
			const k0 = Math.max(0.25, Math.min(2, Math.pow(z, 0.8)));
			const fade = Math.min(1, comet.age / 1.5) * Math.min(1, (28 - comet.age) / 3);
			ctx.fillStyle = C.cream;
			for (let i = 1; i < 36; i++) {
				const k = i / 36;
				const spread = (hash(i, 3, 17) - 0.5) * 16 * k; // fixed scatter, so the tail stays straight
				ctx.globalAlpha = Math.max(0, fade) * 0.55 * (1 - k) * (1 - k);
				const r = (1.9 * (1 - k) + 0.5) * k0;
				ctx.fillRect(cxp + (-ux * k * 190 - uy * spread) * k0 - r, cyp + (-uy * k * 190 + ux * spread) * k0 - r, r * 2, r * 2);
			}
			ctx.globalAlpha = Math.max(0, fade);
			ctx.fillStyle = C.strong;
			ctx.beginPath();
			ctx.arc(cxp, cyp, 2.6 * k0, 0, 6.283);
			ctx.fill();
			if (comet.age > 28) comet = null;
		}

		// ---------- dust close to the camera: moves the most, streaks when you drift fast ----------
		const dust = (() => {
			const r = rng(57);
			return Array.from({ length: 46 }, () => ({ x: r(), y: r(), s: 0.6 + r() * 1.6, o: 0.1 + r() * 0.3, v: 0.4 + r() }));
		})();
		let lastCamX = 0;
		let lastCamY = 0;
		let vx = 0;
		let vy = 0;
		function dustFrame(t, dt, ox, oy) {
			if (dt > 0) {
				const k = 1 - Math.exp(-dt / 0.08);
				vx += ((sky.camX - lastCamX) / dt - vx) * k;
				vy += ((sky.camY - lastCamY) / dt - vy) * k;
				lastCamX = sky.camX;
				lastCamY = sky.camY;
			}
			const sw = W + 80;
			const sh = H + 80;
			ctx.strokeStyle = C.soft;
			ctx.lineCap = 'round';
			for (const d of dust) {
				const x = -40 + wrap(d.x * sw + sky.camX * 0.62 - ox * 46 + t * 3 * d.v, sw);
				const y = -40 + wrap(d.y * sh + sky.camY * 0.62 - oy * 46 + t * 1.4 * d.v, sh);
				const tx = Math.max(-60, Math.min(60, vx * 0.035));
				const ty = Math.max(-60, Math.min(60, vy * 0.035));
				ctx.globalAlpha = d.o;
				ctx.lineWidth = d.s;
				ctx.beginPath();
				ctx.moveTo(x, y);
				ctx.lineTo(x - tx - 0.1, y - ty);
				ctx.stroke();
			}
		}

		// ---------- sizing ----------
		function resize() {
			const rect = canvas.getBoundingClientRect();
			W = Math.max(1, Math.round(rect.width));
			H = Math.max(1, Math.round(rect.height));
			dpr = Math.min(1, window.devicePixelRatio || 1);
			canvas.width = W * dpr;
			canvas.height = H * dpr;
			buildNebula();
			if (reduced) frame(0, 0, 0);
		}

		// ---------- pointer, eased so the sky never jumps ----------
		let tx = 0.5;
		let ty = 0.5;
		let inside = 0;
		let sx = 0.5;
		let sy = 0.5;
		let influence = 0;
		let cxs = -999;
		let cys = -999;
		let hasPointer = false;
		let zs = zoom; // eased zoom so changing pages never jerks the sky
		let warpT = -1;
		let diveS = 0; // the landing streaks, eased so they always fade out on their own
		let zl = sky.zlevel; // the system zoom as the sky sees it, eased too

		const onMove = (ev) => {
			const r = canvas.getBoundingClientRect();
			const x = ev.clientX - r.left;
			const y = ev.clientY - r.top;
			tx = x / r.width;
			ty = y / r.height;
			inside = x >= 0 && y >= 0 && x <= r.width && y <= r.height ? 1 : 0;
			if (!hasPointer) {
				cxs = x;
				cys = y;
				hasPointer = true;
			}
		};
		const onLeave = () => (inside = 0);
		// press space on a space page to jump
		const onSpace = (ev) => {
			if (ev.code !== 'Space' || ev.repeat || !sky.ship) return;
			if (ev.target?.closest?.('input, textarea, select, button, [contenteditable]')) return;
			ev.preventDefault();
			if (warpT < 0) {
				warpT = 0;
				sfx('warp');
			}
		};

		// ---------- one shooting star every so often ----------
		let shot = null;
		let nextShot = 3.5;

		function spawnShot() {
			const r = Math.random;
			shot = {
				x: W * (0.45 + r() * 0.55),
				y: -10 + r() * H * 0.3,
				vx: -(520 + r() * 220),
				vy: 280 + r() * 140,
				age: 0,
				life: 1.15
			};
			nextShot = 14 + r() * 14;
		}

		// ---------- one frame ----------
		function frame(t, dt, w = 0) {
			ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
			ctx.clearRect(0, 0, W, H);

			const z = zs;
			const ox = (sx - 0.5) * 2; // -1..1
			const oy = (sy - 0.5) * 2;
			const mcx = W / 2;
			const mcy = H / 2;
			const bhOn = sky.bhOn;
			const bx = sky.bhX;
			const by = sky.bhY;
			const RS = 24 * sky.bhScale; // event horizon radius

			// nebula drifts the least
			if (neb && settings.nebula) {
				const s = 1 + 0.05 * z + 0.18 * w;
				ctx.save();
				ctx.translate(mcx - ox * 4 + Math.max(-60, Math.min(60, sky.camX * 0.03)), mcy - oy * 4 + Math.max(-60, Math.min(60, sky.camY * 0.03)));
				ctx.scale(s, s);
				// pages with text to read get a much fainter nebula; the open system stays as it was
				const reading = 0.32 + 0.68 * Math.min(1, z / 0.9);
				ctx.globalAlpha = (1 - 0.68 * z) * (1 - 0.85 * sky.galA) * reading; // quieter once the orbits need to be read
				ctx.drawImage(neb, -neb.width / dpr / 2, -neb.height / dpr / 2, neb.width / dpr, neb.height / dpr);
				ctx.globalAlpha = 1;
				ctx.restore();
			}

			if (sky.galA > 0.01) galaxy(t, sky.galA);

			// stars, nearest layers react to the cursor
			const near = [];
			for (let li = 0; li < layers.length; li++) {
				const L = layers[li];
				const s = 1 + L.lean * z + w * (0.3 + 0.25 * li) + (zl - 1) * L.lean * 1.2;
				ctx.fillStyle = li === 2 ? C.strong : C.soft;
				for (const st of L.stars) {
					let x = -PAD + wrap(st.x * (W + PAD * 2) - ox * L.depth + sky.camX * L.cam, W + PAD * 2);
					let y = -PAD + wrap(st.y * (H + PAD * 2) - oy * L.depth + sky.camY * L.cam, H + PAD * 2);
					x = mcx + (x - mcx) * s;
					y = mcy + (y - mcy) * s;

					// gravitational lensing: stars near the black hole are pushed outward, the
					// ones that fall inside the horizon are gone
					if (bhOn > 0.01) {
						const dx = x - bx;
						const dy = y - by;
						const d = Math.hypot(dx, dy) || 1;
						if (d < RS * 0.95 * bhOn) continue;
						if (d < 560) {
							const rE = 44 * bhOn * sky.bhScale;
							const d2 = 0.5 * (d + Math.sqrt(d * d + 4 * rE * rE));
							x = bx + (dx / d) * d2;
							y = by + (dy / d) * d2;
						}
					}

					let prox = 0;
					if (li > 0 && influence > 0.01 && w < 0.05) {
						const dx = x - cxs;
						const dy = y - cys;
						const d = Math.hypot(dx, dy) || 1;
						if (d < 200) {
							prox = (1 - d / 200) * influence;
							const push = (1 - d / 130) * (1 - d / 130) * 11 * influence;
							if (d < 130) {
								x += (dx / d) * push;
								y += (dy / d) * push;
							}
							near.push({ x, y, p: prox });
						}
					}

					let a = st.a;
					if (st.tw) a *= 0.62 + 0.38 * Math.sin(t * st.tw + st.ph);
					a = Math.min(1, a * (1 + prox * 1.4)) * (1 - 0.5 * sky.galA);
					ctx.globalAlpha = a;
					if (w > 0.02) {
						// warp: stars stretch into streaks pointing at the middle
						const dx = x - mcx;
						const dy = y - mcy;
						const d = Math.hypot(dx, dy) || 1;
						const len = w * (30 + 95 * (li + 1)) * Math.min(1, d / (Math.min(W, H) * 0.55) + 0.15);
						ctx.strokeStyle = li === 2 ? C.strong : C.soft;
						ctx.lineWidth = Math.max(0.8, st.r);
						ctx.lineCap = 'round';
						ctx.beginPath();
						ctx.moveTo(x, y);
						ctx.lineTo(x - (dx / d) * len, y - (dy / d) * len);
						ctx.stroke();
					}
					ctx.beginPath();
					ctx.arc(x, y, st.r * (1 + prox * 0.6), 0, 6.283);
					ctx.fill();
				}
			}

			// constellation lines wake up between stars near the cursor
			if (near.length > 1) {
				ctx.strokeStyle = C.strong;
				ctx.lineWidth = 0.8;
				for (let i = 0; i < near.length; i++) {
					for (let j = i + 1; j < near.length; j++) {
						const d = Math.hypot(near[i].x - near[j].x, near[i].y - near[j].y);
						if (d < 150) {
							ctx.globalAlpha = 0.5 * (1 - d / 150) * Math.min(near[i].p, near[j].p);
							ctx.beginPath();
							ctx.moveTo(near[i].x, near[i].y);
							ctx.lineTo(near[j].x, near[j].y);
							ctx.stroke();
						}
					}
				}
			}

			// a pulsar, ticking away in the corner of every page
			{
				const px0 = W * 0.085 - ox * 9;
				const py0 = H * 0.24 - oy * 9;
				const pulse = Math.pow(Math.max(0, Math.sin((t * 2 * Math.PI) / 1.337)), 14);
				ctx.save();
				ctx.translate(px0, py0);
				ctx.rotate(t * 1.9);
				ctx.strokeStyle = C.cream;
				ctx.lineCap = 'round';
				ctx.lineWidth = 1;
				ctx.globalAlpha = 0.1 + 0.5 * pulse;
				ctx.beginPath();
				ctx.moveTo(0, -9);
				ctx.lineTo(0, -56);
				ctx.moveTo(0, 9);
				ctx.lineTo(0, 56);
				ctx.stroke();
				ctx.restore();
				ctx.globalAlpha = 0.18;
				ctx.strokeStyle = C.soft;
				ctx.beginPath();
				ctx.arc(px0, py0, 6.5, 0, 6.283);
				ctx.stroke();
				ctx.globalAlpha = 0.4 + 0.6 * pulse;
				ctx.fillStyle = C.strong;
				ctx.beginPath();
				ctx.arc(px0, py0, 1.5 + 1.5 * pulse, 0, 6.283);
				ctx.fill();
			}

			// the black hole you can drift to: a dotted accretion disc, a thin photon ring
			if (bhOn > 0.01) {
				const ringDots = (rMul, count, speed, back) => {
					const tilt = -0.3;
					for (let k = 0; k < count; k++) {
						const ang = (k / count) * 6.283 + t * speed;
						const isBack = Math.sin(ang) < 0;
						if (isBack !== back) continue;
						const ex = Math.cos(ang) * RS * rMul;
						const ey = Math.sin(ang) * RS * rMul * 0.26;
						const rx = bx + ex * Math.cos(tilt) - ey * Math.sin(tilt);
						const ry = by + ex * Math.sin(tilt) + ey * Math.cos(tilt);
						if (back && Math.hypot(rx - bx, ry - by) < RS) continue;
						const bright = 0.5 + 0.5 * Math.cos(ang - 0.7); // one side of the disc is brighter
						ctx.globalAlpha = bhOn * (0.18 + 0.7 * bright);
						ctx.fillStyle = bright > 0.55 ? C.cream : C.clay;
						ctx.beginPath();
						ctx.arc(rx, ry, 0.8 + 1 * bright, 0, 6.283);
						ctx.fill();
					}
				};
				ringDots(3.3, 130, 0.35, true);
				ringDots(2.2, 80, 0.55, true);
				ctx.globalAlpha = bhOn;
				ctx.fillStyle = C.bg;
				ctx.beginPath();
				ctx.arc(bx, by, RS, 0, 6.283);
				ctx.fill();
				ctx.globalAlpha = bhOn * 0.9;
				ctx.strokeStyle = C.cream;
				ctx.lineWidth = 1.4;
				ctx.beginPath();
				ctx.arc(bx, by, RS * 1.12, 0, 6.283);
				ctx.stroke();
				ringDots(3.3, 130, 0.35, false);
				ringDots(2.2, 80, 0.55, false);
			}

			const passing = settings.comets && !settings.calm;
			if (!reduced && passing) cometFrame(dt);
			if (!sky.lite) dustFrame(t, dt, ox, oy);

			// shooting star
			if (shot) {
				shot.age += dt;
				shot.x += shot.vx * dt;
				shot.y += shot.vy * dt;
				const k = shot.age / shot.life;
				if (k >= 1) shot = null;
				else {
					const fade = Math.sin(Math.PI * Math.min(1, k * 1.15));
					const len = Math.hypot(shot.vx, shot.vy);
					const ux = shot.vx / len;
					const uy = shot.vy / len;
					ctx.strokeStyle = C.strong;
					ctx.lineCap = 'round';
					for (let i = 0; i < 16; i++) {
						const a0 = i * 9;
						const a1 = (i + 1) * 9;
						ctx.globalAlpha = fade * 0.75 * (1 - i / 16);
						ctx.lineWidth = 1.5 * (1 - i / 22);
						ctx.beginPath();
						ctx.moveTo(shot.x - ux * a0, shot.y - uy * a0);
						ctx.lineTo(shot.x - ux * a1, shot.y - uy * a1);
						ctx.stroke();
					}
				}
			}
			ctx.globalAlpha = 1;
		}

		// ---------- loop ----------
		let id = 0;
		const ro = new ResizeObserver(resize);
		ro.observe(canvas);
		resize();

		if (!reduced) {
			window.addEventListener('pointermove', onMove, { passive: true });
			window.addEventListener('keydown', onSpace);
			document.addEventListener('pointerleave', onLeave);
			let last = performance.now();
			let clock = 0;

			let slow = 0; // seconds spent running badly
			let seen = performance.now();
			let prevCam = 0;
			const tick = (now) => {
				const frameGap = Math.min(0.25, (now - seen) / 1000);
				seen = now;
				if (!document.hidden && !sky.lite && settings.perf === 'auto') {
					slow = frameGap > 0.028 ? slow + frameGap : Math.max(0, slow - frameGap);
					if (slow > 2.5) sky.lite = true;
				}
				const cam = sky.camX + sky.camY + sky.zlevel * 1000;
				const busy = warpT >= 0 || diveS > 0.01 || Math.abs(cam - prevCam) > 0.5;
				// rest behind the full map; quieter pages without the ship redraw less often
				if (sky.covered || (!busy && now - last < (sky.lite ? 48 : sky.ship ? 31 : 48))) {
					id = requestAnimationFrame(tick);
					return;
				}
				prevCam = cam;
				const dt = Math.min(0.08, (now - last) / 1000);
				last = now;
				if (!document.hidden && W > 1) {
					clock += dt;
					zs += (zoom - zs) * (1 - Math.exp(-dt / 0.5));
					if (warpT >= 0) {
						warpT += dt;
						if (warpT >= 1.15) warpT = -1;
					}
					diveS += (sky.dive - diveS) * (1 - Math.exp(-dt / (sky.dive > diveS ? 0.08 : 0.3)));
					if (diveS < 0.002 && sky.dive === 0) diveS = 0;
					zl += (sky.zlevel - zl) * (1 - Math.exp(-dt / 0.25));
					const w = Math.max(warpT >= 0 ? Math.pow(Math.sin((Math.PI * warpT) / 1.15), 1.4) : 0, diveS);
					sky.warp = w;
					sx += (tx - sx) * (1 - Math.exp(-dt / 0.7));
					sy += (ty - sy) * (1 - Math.exp(-dt / 0.7));
					influence += (inside - influence) * (1 - Math.exp(-dt / 0.35));
					cxs += (tx * W - cxs) * (1 - Math.exp(-dt / 0.09));
					cys += (ty * H - cys) * (1 - Math.exp(-dt / 0.09));
					nextShot -= dt;
					if (!shot && nextShot <= 0 && settings.comets && !settings.calm) spawnShot();
					frame(clock, dt, w);
				}
				id = requestAnimationFrame(tick);
			};
			id = requestAnimationFrame(tick);
		}

		return () => {
			cancelAnimationFrame(id);
			ro.disconnect();
			window.removeEventListener('pointermove', onMove);
			window.removeEventListener('keydown', onSpace);
			document.removeEventListener('pointerleave', onLeave);
		};
	});
</script>

<canvas bind:this={canvas} aria-hidden="true"></canvas>

<style>
	canvas {
		position: absolute;
		inset: 0;
		display: block;
		width: 100%;
		height: 100%;
		pointer-events: none;
	}
</style>
