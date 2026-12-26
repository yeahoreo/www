<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import Glyph from '$lib/components/Glyph.svelte';
	import PlaceholderFrame from '$lib/components/PlaceholderFrame.svelte';
	import Sun from '$lib/components/Sun.svelte';
	import Belt from '$lib/components/Belt.svelte';
	import GalaxyMap from '$lib/components/GalaxyMap.svelte';
	import { settings } from '$lib/settings.svelte.js';
	import { sfx } from '$lib/audio.js';
	import { sky } from '$lib/sky.svelte.js';

	// explore=false: small planets riding the cookie rings (home). explore=true: the full
	// solar system. flipping it glides everything between the two layouts.
	let { projects: allProjects = [], explore = true, fill = false, onexplore = null } = $props();

	// projects are grouped into solar systems: by the `system` field if you set one, otherwise
	// eight to a system. only one system is shown at a time; the galaxy map links them.
	const SYSTEM_SIZE = 8;
	let sysIdx = $state(0);
	const systemsList = $derived.by(() => {
		if (allProjects.some((p) => p.system)) {
			const order = [];
			const map = new Map();
			for (const p of allProjects) {
				const n = p.system ?? 'oreo';
				if (!map.has(n)) {
					map.set(n, []);
					order.push(n);
				}
				map.get(n).push(p);
			}
			return order.map((n) => ({ name: n, list: map.get(n) }));
		}
		const out = [];
		for (let i = 0; i < allProjects.length; i += SYSTEM_SIZE) {
			out.push({ name: i === 0 ? 'oreo' : `system ${out.length + 1}`, list: allProjects.slice(i, i + SYSTEM_SIZE) });
		}
		return out.length ? out : [{ name: 'oreo', list: [] }];
	});
	const projects = $derived(systemsList[Math.min(sysIdx, systemsList.length - 1)].list);

	// everything below is computed from how many projects there are, so adding one to
	// site.js just adds another planet on a new outer orbit and the system grows to fit
	const SIZES = [34, 40, 36, 30];
	const PALETTE = ['--accent-gold', '--accent-sage', '--accent-sky', '--accent-clay', '--accent-rose', '--accent-mint', '--accent-amber', '--accent-lilac'];
	const t01 = (i) => (projects.length > 1 ? i / (projects.length - 1) : 0.5);
	const radFrac = (i) => lerp(0.34, 0.92, t01(i)); // full view, fraction of reach
	const ambFrac = (i) => lerp(19, 47, t01(i)); // home view, in vmin, matches the cookie rings
	const periodOf = (i) => lerp(70, 170, t01(i)); // seconds per lap, outer planets are slower
	const startOf = (i) => -0.9 + i * 2.39996; // golden angle, so any count spreads out
	const accentOf = (p, i) => p?.accent ?? PALETTE[i % PALETTE.length];

	// a stable look for projects that do not have a hand-made planet yet
	const hashOf = (str) => {
		let h = 0;
		for (const c of str) h = (h * 31 + c.charCodeAt(0)) >>> 0;
		return h;
	};
	const KINDS = { 'akkas-collection': 'gem', roamly: 'ring', atmos: 'clouds', 'oreos-cafe': 'cookie' };
	const kindOf = (p) => KINDS[p.slug] ?? ['bands', 'ring', 'clouds', 'dots'][hashOf(p.slug) % 4];
	const moonsOf = (p) => {
		if (MOONS[p.slug]) return MOONS[p.slug];
		const h = hashOf(p.slug);
		return h % 3 === 0 ? [] : [{ r: 28 + (h % 5), s: 1.6 + (h % 3) * 0.4, dur: 8 + (h % 9) }];
	};
	const INTENT_MS = 1100; // hover this long on the home view to open the system
	const CARD_W = 304;
	const K = $derived(Math.min(1.9, 1.25 + 0.04 * Math.max(0, projects.length - 4))); // bigger than the screen so there is somewhere to drift, and more so with more planets

	// halftone shading: a hex grid of dots that grow toward the unlit side of each planet,
	// the same dot language as the nebula. light comes from the upper left.
	const SHADE = (() => {
		const out = [];
		const sp = 3.1;
		const L = [-0.55, -0.62, 0.56];
		for (let row = 0; row < 28; row++) {
			for (let col = 0; col < 28; col++) {
				const x = 19 + col * sp + (row % 2) * (sp / 2);
				const y = 19 + row * sp * 0.866;
				const nx = (x - 40) / 20;
				const ny = (y - 40) / 20;
				const d2 = nx * nx + ny * ny;
				if (d2 > 1.04) continue;
				const nz = Math.sqrt(Math.max(0, 1 - d2));
				const lit = nx * L[0] + ny * L[1] + nz * L[2];
				if (lit < 0.42) out.push({ x, y, r: ((0.42 - lit) / 0.42) * 1.65 + 0.15 });
			}
		}
		return out;
	})();
	const SHADE_D = SHADE.map((d) => `M${(d.x - d.r).toFixed(2)} ${d.y.toFixed(2)}a${d.r.toFixed(2)} ${d.r.toFixed(2)} 0 1 0 ${(d.r * 2).toFixed(2)} 0a${d.r.toFixed(2)} ${d.r.toFixed(2)} 0 1 0 ${(-d.r * 2).toFixed(2)} 0`).join('');

	// the shading dots are drawn lit from the upper left; turning them makes every planet's
	// day side face the sun wherever it is on its orbit
	const LIGHT = Math.atan2(-0.62, -0.55);
	const towardSun = (x, y) => Math.round((((Math.atan2(cy - y, cx - x) - LIGHT) * 180) / Math.PI) / 4) * 4;

	const MOONS = {
		'akkas-collection': [{ r: 31, s: 2.1, dur: 12 }],
		atmos: [
			{ r: 30, s: 1.9, dur: 17 },
			{ r: 25, s: 1.4, dur: 9 }
		],
		'oreos-cafe': [{ r: 31, s: 2.4, dur: 7 }]
	};

	const lerp = (a, b, t) => a + (b - a) * t;
	const ease = (t) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);

	let W = $state(0);
	let H = $state(0);
	// orbit height / width in the full view: a gentle tilt, taller on portrait screens
	const RATIO = $derived(H > W ? 1.15 : 0.52);
	let cardH = $state(150);
	let e = $state(explore ? 1 : 0); // eased 0..1 blend between the two layouts
	const SLOTS = Math.max(allProjects.length, SYSTEM_SIZE);
	let angles = $state(Array.from({ length: SLOTS }, (_, i) => startOf(i)));
	let active = $state(-1);
	let lastShown = $state(0);
	let glide = $state(false);
	let cam = $state({ x: 0, y: 0 }); // camera drift in px
	let dragging = $state(false);
	let zs = $state(1); // smoothed zoom, 0.45 .. 3.2
	let zt = 1; // where the zoom is heading
	let zAnchor = { x: 0, y: 0 }; // the point under the cursor that should stay put while zooming
	let earthA = $state(1.2);
	let earthHot = $state(false);
	let landing = $state(-1); // index of the planet we are flying into
	let ls = $state(1); // extra swell of the landing planet, driven by the loop
	let mb = $state(0); // motion blur in px, peaks when the camera is moving fastest
	let landStart = 0;
	let landZ0 = 1;
	let landFinal = 15;
	let landTimers = [];
	let near = $state(Array.from({ length: SLOTS }, () => 0)); // 0..1, how close the ship is to each planet
	let dist = $state(Array.from({ length: SLOTS }, () => 999));
	let sNear = $state([0, 0, 0, 0]); // how close the ship is to the hidden things
	let pendingSys = -1; // a star we are flying to
	let touch = $state(false); // no hover: tap to scan, tap again to land
	let tapped = -1;
	const fingers = new Map();
	let pinch = 0;
	let mapOpen = $state(false);
	let found = $state({}); // hidden things logged so far, kept in this browser
	let toast = $state('');
	let toastTimer = 0;
	let jumpTimer = 0;
	let heading = $state(0);
	let mapAngles = $state([]); // angles for the mini-map, refreshed a few times a second
	let mapAge = 1;
	let sceneEl;
	let drag = null;
	let vel = { x: 0, y: 0 };
	let flight = null; // { i } follow a planet, or { x, y } go to a spot
	const ptr = { x: -999, y: -999, inside: false };
	let glideTimer = 0;
	let reduced = $state(false);

	let intentTimer = 0;

	const v = $derived(Math.min(W, H) / 100);
	const narrow = $derived(W > 0 && W < 640); // phones
	// sized so the outermost of four orbits sits fully on screen, both ways; more projects
	// make the system (K) larger than that, to be drifted through
	const reach = $derived(Math.max(120, Math.min((W / 2 - (narrow ? 24 : 90)) / 1.15, (H / 2 - 40) / (RATIO * 1.15))));
	const cx = $derived(lerp(narrow ? W * 0.7 : W - 24 * v, W / 2, e) + cam.x * e);
	const cy = $derived(lerp(narrow ? H * 0.17 : H / 2, H / 2, e) + cam.y * e);
	const amb = $derived(narrow ? 0.6 : 1);
	const ratio = $derived(lerp(1, RATIO, e));
	const erx = (i) => reach * K * radFrac(i); // orbit radius in the full view
	const rx = (i) => lerp(ambFrac(i) * v * amb, erx(i) * zs, e);
	const worldR = $derived(reach * K * radFrac(Math.max(0, projects.length - 1)));
	const msc = $derived(150 / (2 * worldR * 1.08)); // mini-map scale
	const mapH = $derived(150 * RATIO);
	// the whole map is far bigger than the system: secrets live several system-widths out
	const limX = $derived(worldR * 26 * zs); // the whole galaxy
	const limY = $derived(worldR * 26 * zs);
	const clampX = (x) => Math.max(-limX, Math.min(limX, x));
	const clampY = (y) => Math.max(-limY, Math.min(limY, y));
	const px = (i) => cx + Math.cos(angles[i]) * rx(i);
	const py = (i) => cy + Math.sin(angles[i]) * rx(i) * ratio;
	const zk = $derived(lerp(1, Math.pow(zs, 0.6), e)); // planets grow slower than distances so they stay clickable
	const sizeOf = (i) => SIZES[i % 4] * lerp(0.72, 1, e) * zk;
	const sunSize = $derived(lerp(21 * v * amb, 104 * zk * (narrow ? 0.58 : 1), e));
	const earthR = $derived(lerp(14.7 * v * amb, reach * K * 0.2 * zs, e));
	const earthSize = $derived(lerp(11, 17, e) * zk);
	const earthX = $derived(cx + Math.cos(earthA) * earthR);
	const earthY = $derived(cy + Math.sin(earthA) * earthR * ratio);
	const lod = $derived(Math.max(0, Math.min(1, (zs - 0.5) / 0.3))); // names fade out when zoomed far out
	const beltR = $derived((rx(1) + rx(2)) / 2);

	// the galaxy: 16 system-widths across. the home system sits on one arm, the black hole at
	// the core, and a few things to find out in the dark. positions are in system-widths
	// from the home system.
	const GAL_R = 16;
	const SECRETS = [
		{ id: 'bh', x: -9.0, y: -3.2, name: 'galactic core', fact: 'a black hole. nothing gets out, not even light.' },
		{ id: 'pulsar', x: -6.2, y: 5.0, name: 'pulsar', fact: 'a spinning neutron star sweeping its beam like a lighthouse.' },
		{ id: 'jb', x: 7.0, y: -5.4, name: 'j1407b', fact: 'a giant planet with rings roughly 200x bigger than saturn\'s.' },
		{ id: 'qs', x: 4.6, y: 9.2, name: 'quasi-star', fact: 'a theoretical giant star with a black hole inside it.' }
	];
	const starPos = (n) => {
		if (n === 0) return { x: 0, y: 0 };
		const a = 0.5 + n * 2.4;
		const r = 2.3 + 0.55 * n;
		return { x: Math.cos(a) * r, y: Math.sin(a) * r };
	};
	const org = $derived(starPos(sysIdx)); // the system we are in is the origin
	const toScr = (ux, uy) => ({ x: cx + (ux - org.x) * worldR * e * zs, y: cy + (uy - org.y) * worldR * e * zs });
	const sp = $derived(SECRETS.map((o) => toScr(o.x, o.y)));
	const bhS = $derived(sp[0]);
	const plS = $derived(sp[1]);
	const jbS = $derived(sp[2]);
	const qsS = $derived(sp[3]);
	const ga = $derived(Math.max(0, Math.min(1, (0.3 - zs) / 0.16))); // 0 in the system, 1 out in the galaxy
	const gaS = $derived(ga * ga * (3 - 2 * ga));

	const shown = $derived(active >= 0 ? active : lastShown);

	const card = $derived.by(() => {
		if (!projects.length || W === 0) return { x: 0, y: 0 };
		const x = px(shown);
		const y = py(shown);
		const gap = sizeOf(shown) / 2 + 22;
		let left = x < W / 2 ? x + gap : x - gap - CARD_W;
		left = Math.max(12, Math.min(W - CARD_W - 12, left));
		const top = Math.max(12, Math.min(H - cardH - 12, y - cardH / 2));
		return { x: left, y: top };
	});

	function zoomBy(f, ax = 0, ay = 0) {
		if (!explore || landing >= 0) return;
		zt = Math.max(0.05, Math.min(3.2, zt * f));
		zAnchor = { x: ax, y: ay };
	}

	const view = $derived({
		x: org.x - cam.x / (zs * worldR || 1),
		y: org.y - cam.y / (zs * worldR || 1)
	});

	function discover(o) {
		if (found[o.id]) return;
		found[o.id] = true;
		sfx('found');
		toast = `signal logged: ${o.name}`;
		clearTimeout(toastTimer);
		toastTimer = setTimeout(() => (toast = ''), 3200);
		try {
			localStorage.setItem('oreo-found', JSON.stringify(found));
		} catch {
			// private browsing: the log just lasts for this visit
		}
	}

	// fast travel from the map: a short burst of warp while the camera covers the distance
	function goTo(x, y) {
		sfx('warp');
		mapOpen = false;
		pendingSys = -1;
		flight = { w: { x, y } };
		vel = { x: 0, y: 0 };
		zt = 1;
		zAnchor = { x: 0, y: 0 };
		sky.dive = 0.6;
		clearTimeout(jumpTimer);
		jumpTimer = setTimeout(() => (sky.dive = 0), 650);
	}

	function goStar(n) {
		if (n === sysIdx) return goTo(starPos(n).x, starPos(n).y);
		mapOpen = false;
		warpTo(n);
	}

	function warpTo(n) {
		if (n === sysIdx || landing >= 0) return;
		pendingSys = n;
		const p = starPos(n);
		flight = { x: clampX(-(p.x - org.x) * worldR * zs), y: clampY(-(p.y - org.y) * worldR * zs) };
		vel = { x: 0, y: 0 };
	}

	// the camera has arrived at a star: make it the origin without moving anything on screen,
	// then pull in so its planets appear
	function enterSystem(n) {
		const p = starPos(n);
		cam.x += (p.x - org.x) * worldR * zs;
		cam.y += (p.y - org.y) * worldR * zs;
		sysIdx = n;
		pendingSys = -1;
		flight = { x: 0, y: 0 };
		zt = 1;
		zAnchor = { x: 0, y: 0 };
		active = -1;
	}

	function flyTo(i) {
		flight = { i };
		vel = { x: 0, y: 0 };
	}

	function pinchState() {
		const [a, b] = [...fingers.values()];
		return { d: Math.hypot(a.x - b.x, a.y - b.y), x: (a.x + b.x) / 2, y: (a.y + b.y) / 2 };
	}

	function down(ev) {
		if (!explore || landing >= 0) return;
		fingers.set(ev.pointerId, { x: ev.clientX, y: ev.clientY });
		tapped = -1;
		if (fingers.size === 2) {
			ev.currentTarget.setPointerCapture(ev.pointerId);
			pinch = pinchState().d;
			drag = null;
			dragging = false;
			return;
		}
		drag = { x: ev.clientX, y: ev.clientY, t: performance.now() };
		dragging = true;
		flight = null;
		vel = { x: 0, y: 0 };
		active = -1;
		ev.currentTarget.setPointerCapture(ev.pointerId);
	}

	function move(ev) {
		if (fingers.has(ev.pointerId)) fingers.set(ev.pointerId, { x: ev.clientX, y: ev.clientY });
		if (fingers.size === 2 && pinch) {
			const p = pinchState();
			const r = sceneEl.getBoundingClientRect();
			zoomBy(p.d / pinch, p.x - r.left - W / 2, p.y - r.top - H / 2);
			pinch = p.d;
			return;
		}
		if (!drag) return;
		const now = performance.now();
		const dt = Math.max(1, now - drag.t) / 1000;
		const dx = ev.clientX - drag.x;
		const dy = ev.clientY - drag.y;
		cam.x = clampX(cam.x + dx);
		cam.y = clampY(cam.y + dy);
		vel = { x: vel.x * 0.4 + (dx / dt) * 0.6, y: vel.y * 0.4 + (dy / dt) * 0.6 };
		drag = { x: ev.clientX, y: ev.clientY, t: now };
	}

	function up(ev) {
		fingers.delete(ev.pointerId);
		if (fingers.size < 2) pinch = 0;
		drag = null;
		dragging = false;
	}

	function mapClick() {
		mapOpen = true;
	}

	const two = (n) => String(n).padStart(2, '0');

	// the thin line that ties the panel to its planet
	const lead = $derived.by(() => {
		if (!projects[shown]) return { x1: 0, y1: 0, x2: 0, y2: 0 };
		const x = px(shown);
		const y = py(shown);
		const x2 = card.x < x ? card.x + CARD_W : card.x;
		const y2 = Math.max(card.y + 14, Math.min(card.y + cardH - 14, y - 34));
		const d = Math.hypot(x2 - x, y2 - y) || 1;
		const r = sizeOf(shown) / 2 + 8;
		return { x1: x + ((x2 - x) / d) * r, y1: y + ((y2 - y) / d) * r, x2, y2 };
	});

	function enter(i) {
		if (dragging || landing >= 0) return;
		// the card only travels when it is already showing and you move to another planet;
		// otherwise it just appears where it belongs
		if (explore && active >= 0 && active !== i) {
			glide = true;
			clearTimeout(glideTimer);
			glideTimer = setTimeout(() => (glide = false), 800);
		}
		if (active !== i) sfx('hover');
		active = i;
		lastShown = i;
		if (!explore && !touch) {
			clearTimeout(intentTimer);
			intentTimer = setTimeout(() => onexplore?.(), INTENT_MS);
		}
	}

	function leave(i) {
		if (touch) return; // a finger lifting is not a hover ending
		if (active === i) active = -1;
		clearTimeout(intentTimer);
	}

	const LAND_MS = 650;
	const LAND_ZOOM = 12; // how far the camera pushes in before the planet fills the screen

	function cancelLanding() {
		landTimers.forEach(clearTimeout);
		landTimers = [];
		landing = -1;
		ls = 1;
		mb = 0;
		zt = landZ0; // the camera pulls back out from wherever it got to
		zAnchor = { x: 0, y: 0 };
		sky.landing = false;
		sky.dive = 0;
		sky.flood = null;
	}

	function land(i, href) {
		if (landing >= 0) return;
		sfx('land');
		landing = i;
		sky.landing = true;
		active = i;
		lastShown = i;
		flyTo(i);
		landStart = performance.now();
		landZ0 = zs;
		zt = zs;
		// the size the planet needs to cover the screen once the camera is that close
		landFinal = (Math.hypot(W, H) * 1.4) / (SIZES[i % 4] * Math.pow(LAND_ZOOM, 0.6));
		const accent = accentOf(projects[i], i);
		landTimers = [
			setTimeout(() => (sky.flood = `color-mix(in srgb, var(${accent}) 90%, var(--surface-0))`), LAND_MS - 160),
			setTimeout(() => goto(href), LAND_MS)
		];
	}

	function click(ev, i) {
		// on touch the first tap scans the planet, the second one lands
		if (explore && touch && tapped !== i) {
			ev.preventDefault();
			tapped = i;
			enter(i);
			return;
		}
		if (explore && !reduced && ev.button === 0 && !ev.metaKey && !ev.ctrlKey && !ev.shiftKey && !ev.altKey) {
			ev.preventDefault();
			land(i, `/projects/${projects[i].slug}`);
			return;
		}
		if (!explore) {
			ev.preventDefault();
			clearTimeout(intentTimer);
			onexplore?.();
		}
	}

	// leaving the home view cancels any pending hover-open
	$effect(() => {
		if (explore) clearTimeout(intentTimer);
	});

	$effect(() => {
		sky.covered = mapOpen && explore;
		if (sky.covered) sfx('open');
	});

	$effect(() => {
		sky.zoom = e;
		sky.camX = cam.x * e;
		sky.camY = cam.y * e;
		sky.zlevel = zs;
		sky.bhScale = Math.pow(zs, 0.7);
	});

	// reduced motion: no drifting, and the layouts swap without travelling
	$effect(() => {
		if (reduced) e = explore ? 1 : 0;
	});

	onMount(() => {
		reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		sky.ship = true;
		touch = window.matchMedia('(hover: none)').matches;
		try {
			found = JSON.parse(localStorage.getItem('oreo-found') ?? '{}') || {};
		} catch {
			found = {};
		}

		const onPtr = (ev) => {
			ptr.x = ev.clientX;
			ptr.y = ev.clientY;
			ptr.inside = true;
		};
		const onOut = () => (ptr.inside = false);
		const onKey = (ev) => {
			if (ev.key === 'Escape' && mapOpen) {
				ev.stopImmediatePropagation();
				mapOpen = false;
			} else if (ev.key === 'Escape' && landing >= 0) {
				ev.stopImmediatePropagation();
				active = -1;
				cancelLanding();
			}
		};
		const onZoomKey = (ev) => {
			if (!explore || ev.metaKey || ev.ctrlKey || ev.altKey) return;
			if (ev.target?.closest?.('input, textarea, select, [contenteditable]')) return;
			if (ev.key === 'm' || ev.key === 'M') mapOpen = !mapOpen;
			else if (mapOpen) return;
			else if (ev.key === '+' || ev.key === '=') zoomBy(1.25);
			else if (ev.key === '-' || ev.key === '_') zoomBy(0.8);
			else if (ev.key === '0') zt = 1;
		};
		window.addEventListener('keydown', onKey, true);
		window.addEventListener('keydown', onZoomKey);

		// scroll to zoom toward the cursor (a trackpad pinch arrives as ctrl + wheel)
		const onWheel = (ev) => {
			if (!explore || landing >= 0) return;
			ev.preventDefault();
			const r = sceneEl.getBoundingClientRect();
			const f = Math.exp(-ev.deltaY * (ev.ctrlKey ? 0.01 : 0.0016));
			zoomBy(f, ev.clientX - r.left - W / 2, ev.clientY - r.top - H / 2);
		};
		sceneEl.addEventListener('wheel', onWheel, { passive: false });
		window.addEventListener('pointermove', onPtr, { passive: true });
		document.addEventListener('pointerleave', onOut);

		let id = 0;
		if (!reduced) {
			let lastView = { x: 0, y: 0 };
			let speed = 1; // orbit speed, eased toward a stop while something is hovered
			let p = explore ? 1 : 0; // linear progress of the layout change
			let last = performance.now();

			const tick = (now) => {
				const dt = Math.min(0.05, (now - last) / 1000);
				last = now;

				if (W > 0 && !document.hidden) {
					speed += ((active >= 0 || earthHot || settings.calm ? 0 : 1) - speed) * (1 - Math.exp(-dt / 0.4));
					earthA += ((Math.PI * 2) / 46) * speed * dt;
					mapAge += dt;
					if (mapAge > 0.25) {
						mapAge = 0;
						mapAngles = angles.slice();
					}
					for (let i = 0; i < angles.length; i++) {
						angles[i] += ((Math.PI * 2) / periodOf(i)) * speed * dt;
					}

					// the landing: a camera push-in. exponential zoom keeps the speed feeling constant,
					// the layers part at different rates, then the planet swells to fill the view
					if (landing >= 0) {
						const t = Math.min(1, (performance.now() - landStart) / LAND_MS);
						const et = t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
						const next = landZ0 * Math.pow(LAND_ZOOM / landZ0, et);
						const ratio = next / zs;
						zs = next;
						zt = next;
						cam.x *= ratio;
						cam.y *= ratio;
						const sw = Math.max(0, Math.min(1, (t - 0.45) / 0.55));
						ls = Math.pow(landFinal, sw * sw * (3 - 2 * sw));
						sky.dive = 0.85 * Math.max(0, Math.min(1, (t - 0.05) / 0.6));
						// the blur follows the speed of the zoom, like a shutter on a fast move
						mb = 9 * Math.pow(Math.sin(Math.PI * Math.min(1, t * 1.05)), 1.3);
					}

					// zoom eases toward its target while the point under the cursor stays where it is
					if (!explore) {
						zt = 1;
						zAnchor = { x: 0, y: 0 };
					}
					if (Math.abs(zt - zs) > 0.0004) {
						const next = zs + (zt - zs) * (1 - Math.exp(-dt / 0.13));
						const ratio = next / zs;
						zs = next;
						cam.x = clampX(zAnchor.x - (zAnchor.x - cam.x) * ratio);
						cam.y = clampY(zAnchor.y - (zAnchor.y - cam.y) * ratio);
					}

					// camera: drag follows the hand, letting go coasts, a flight eases in
					if (!explore) {
						const k = Math.exp(-dt / 0.35);
						cam.x *= k;
						cam.y *= k;
						flight = null;
						vel = { x: 0, y: 0 };
					} else if (!drag) {
						if (flight) {
							const tx = flight.i != null ? -Math.cos(angles[flight.i]) * erx(flight.i) * zs : flight.w ? -(flight.w.x - org.x) * worldR * zs : flight.x;
							const ty = flight.i != null ? -Math.sin(angles[flight.i]) * erx(flight.i) * RATIO * zs : flight.w ? -(flight.w.y - org.y) * worldR * zs : flight.y;
							const k = 1 - Math.exp(-dt / (landing >= 0 ? 0.1 : 0.4)); // a landing centres the planet quickly
							cam.x += (clampX(tx) - cam.x) * k;
							cam.y += (clampY(ty) - cam.y) * k;
							if (flight.i == null) {
								const left = Math.hypot(cam.x - clampX(tx), cam.y - clampY(ty));
								if (pendingSys >= 0 && left < 8) enterSystem(pendingSys);
								else if (left < 2) flight = null;
							}
						} else if (Math.abs(vel.x) + Math.abs(vel.y) > 2) {
							cam.x = clampX(cam.x + vel.x * dt);
							cam.y = clampY(cam.y + vel.y * dt);
							const k = Math.exp(-dt / 0.55);
							vel = { x: vel.x * k, y: vel.y * k };
						}
					}

					// the scan: planets wake up as the ship gets close
					if (sceneEl) {
						const r = sceneEl.getBoundingClientRect();
						const mx = ptr.x - r.left;
						const my = ptr.y - r.top;
						for (let i = 0; i < near.length; i++) {
							const d = Math.hypot(px(i) - mx, py(i) - my);
							const t = explore && !dragging && ptr.inside ? Math.max(0, 1 - d / 230) : 0;
							let nx = near[i] + (t - near[i]) * (1 - Math.exp(-dt / 0.2));
							if (nx < 0.005) nx = 0;
							if (Math.abs(nx - near[i]) > 0.004 || nx === 0) near[i] = nx;
							if (nx > 0 && Math.abs(d - dist[i]) > 4) dist[i] = d;
						}

						// tell the sky where the black hole is, and wake the captions as the ship nears
						sky.bhX = r.left + bhS.x;
						sky.bhY = r.top + bhS.y;
						const base = Math.max(0, Math.min(1, (e - 0.88) / 0.12));
						sky.bhOn = landing >= 0 ? Math.max(0, Math.min(base, sky.bhOn - dt * 3)) : base;
						if (drag || (flight && Math.hypot(view.x - lastView.x, view.y - lastView.y) > 0.01)) {
							const dx = view.x - lastView.x;
							const dy = view.y - lastView.y;
							if (Math.hypot(dx, dy) > 0.002) heading = ((Math.atan2(dx, -dy) * 180) / Math.PI + 360) % 360;
						}
						lastView = { x: view.x, y: view.y };

						sky.originX = r.left + cx;
						sky.originY = r.top + cy;
						sky.originOn = true;
						sky.galX = bhS.x + r.left;
						sky.galY = bhS.y + r.top;
						sky.galScale = GAL_R * worldR * zs;
						sky.galA = explore ? gaS : 0;
						const spots = [bhS, plS, jbS, qsS];
						for (let k = 0; k < 4; k++) {
							const d = Math.hypot(spots[k].x - mx, spots[k].y - my);
							const tgt = explore && !dragging && ptr.inside ? Math.max(0, 1 - d / (k ? 240 : 200)) : 0;
							sNear[k] += (tgt - sNear[k]) * (1 - Math.exp(-dt / 0.25));
							// you have to actually visit: not from the far galaxy view
							if (tgt > 0.35 && zs >= 0.25) discover(SECRETS[k]);
						}
					}

					// the layout always travels from where it is toward where it should be
					const target = explore ? 1 : 0;
					if (p !== target) {
						const step = dt / 1.3;
						p = Math.abs(target - p) <= step ? target : p + Math.sign(target - p) * step;
						e = ease(p);
					}

				}
				id = requestAnimationFrame(tick);
			};
			id = requestAnimationFrame(tick);
		}

		return () => {
			cancelAnimationFrame(id);
			clearTimeout(intentTimer);
			clearTimeout(glideTimer);
			sky.ship = false;
			sky.dive = 0;
			sky.zoom = 0;
			sky.camX = 0;
			sky.camY = 0;
			sky.bhOn = 0;
			sky.galA = 0;
			sky.originOn = false;
			sky.covered = false;
			clearTimeout(toastTimer);
			clearTimeout(jumpTimer);
			sky.zlevel = 1;
			sky.bhScale = 1;
			window.removeEventListener('pointermove', onPtr);
			document.removeEventListener('pointerleave', onOut);
			window.removeEventListener('keydown', onKey, true);
			window.removeEventListener('keydown', onZoomKey);
			sceneEl?.removeEventListener('wheel', onWheel);
			landTimers.forEach(clearTimeout);
			sky.landing = false;
		};
	});
</script>

<div
	class="scene"
	class:fill
	class:explore
	class:ready={W > 0}
	class:touch
	class:has-active={active >= 0}
	class:landing={landing >= 0}
	bind:clientWidth={W}
	bind:clientHeight={H}
	bind:this={sceneEl}
	style:--lod={lod}
	style:--sys={1 - gaS}
	style:--mb={mb}
>
	{#if !sky.lite}
		<div class="beltwrap" style:opacity={1 - gaS}>
			<Belt {cx} {cy} rx={beltR} ry={beltR * ratio} width={W} height={H} scale={zk * lerp(0.8, 1, e)} />
		</div>
	{/if}

	<svg class="orbits" width={W} height={H} viewBox="0 0 {W || 1} {H || 1}" aria-hidden="true">
		{#each projects as project, i (project.slug)}
			<ellipse
				class="orbit"
				class:hot={active === i}
				cx={cx}
				cy={cy}
				rx={rx(i)}
				ry={rx(i) * ratio}
				pathLength="1"
				style:--d="{0.15 + i * 0.18}s"
				style:--planet="var({accentOf(project, i)})"
			/>
		{/each}
		<ellipse class="orbit" cx={cx} cy={cy} rx={earthR} ry={earthR * ratio} pathLength="1" style:--d="0.05s" />
		<!-- survey ticks every ten degrees, and each orbit's distance, like an old orrery -->
		{#each projects as project, i (project.slug)}
			<ellipse class="ticks" {cx} {cy} rx={rx(i)} ry={rx(i) * ratio} pathLength="360" />
			<text class="olabel" x={cx + rx(i) + 6} y={cy - 4} style:opacity={e * lod * 0.9}>{(erx(i) / 380).toFixed(2)} au</text>
		{/each}
	</svg>

	<div class="sun" aria-hidden="true" style:left="{cx}px" style:top="{cy}px" style:width="{sunSize}px" style:height="{sunSize}px">
		<Sun size={sunSize} bright={lerp(0.82, 1, e)} />
	</div>

	<!-- the far reaches: a giant with huge rings around its own star, a pulsar, a quasi-star.
	     the black hole at the galactic core is drawn by the sky -->
	<div class="secret jb" style:left="{jbS.x}px" style:top="{jbS.y}px" style:--vis={e * e} style:--z={Math.pow(zs, 0.7)} aria-hidden="true">
		<svg viewBox="-170 -50 340 100">
			<g transform="rotate(-14)">
				{#each [0, 1, 2, 3, 5, 6, 8, 9] as k (k)}
					<ellipse class="jr" class:dash={k % 3 === 1} cx="0" cy="0" rx={50 + k * 12} ry={(50 + k * 12) * 0.27} />
				{/each}
			</g>
			<circle class="jd" r="15" />
			<path class="jmark" d="M-14.4 -4H14.4M-13.7 5H13.7" />
		</svg>
		<div class="cap jbcap" style:opacity={sNear[2]}>
			<p class="t">j1407b</p>
			<p class="b">a giant planet wearing rings roughly 200x bigger than saturn's. found by watching a star flicker.</p>
		</div>
	</div>
	<div class="secret pl" style:left="{plS.x}px" style:top="{plS.y}px" style:--vis={e * e} style:--z={Math.pow(zs, 0.7)} aria-hidden="true">
		<svg viewBox="0 0 120 120">
			<g class="pbeam"><path d="M60 52V4M60 68V116" /></g>
			<circle class="pring" cx="60" cy="60" r="9" />
			<circle class="pcore" cx="60" cy="60" r="3.4" />
		</svg>
		<div class="cap plcap" style:opacity={sNear[1]}>
			<p class="t">pulsar</p>
			<p class="b">a neutron star spinning many times a second, sweeping its beam across space like a lighthouse.</p>
		</div>
	</div>
	<div class="secret qs" style:left="{qsS.x}px" style:top="{qsS.y}px" style:--vis={e * e} style:--z={Math.pow(zs, 0.7)} aria-hidden="true">
		<svg viewBox="0 0 120 120">
			<circle class="qh" cx="60" cy="60" r="40" />
			<circle class="qh2" cx="60" cy="60" r="27" />
			<circle class="qcore" cx="60" cy="60" r="6" />
		</svg>
		<div class="cap qscap" style:opacity={sNear[3]}>
			<p class="t">quasi-star</p>
			<p class="b">a giant star with a black hole inside it. a theory from the early universe. nobody has ever seen one.</p>
		</div>
	</div>
	<div class="secret bh" style:left="{bhS.x}px" style:top="{bhS.y}px" style:--vis={e * e} aria-hidden="true">
		<div class="cap bhcap" style:opacity={sNear[0]}>
			<p class="t">galactic core</p>
			<p class="b">a black hole. nothing gets out, not even light. i have been into these since i was a kid.</p>
		</div>
	</div>

	<!-- other solar systems, as stars on the galaxy map. fly to one and its planets appear -->
	{#each systemsList as sys, n (sys.name + n)}
		{#if n !== sysIdx}
			{@const gp = toScr(starPos(n).x, starPos(n).y)}
			<button
				class="gstar"
				type="button"
				style:left="{gp.x}px"
				style:top="{gp.y}px"
				style:--g={gaS}
				style:pointer-events={gaS > 0.35 ? 'auto' : 'none'}
				aria-label="fly to {sys.name}"
				onclick={() => warpTo(n)}
			>
				<i></i><span>{sys.name}</span>
			</button>
		{/if}
	{/each}
	<span class="starlabel" aria-hidden="true" style:left="{cx}px" style:top="{cy}px" style:opacity={gaS}>{systemsList[Math.min(sysIdx, systemsList.length - 1)].name}</span>

	<!-- grab anywhere that is not a planet to drift -->
	<div
		class="drag"
		class:on={explore}
		class:grabbing={dragging}
		onpointerdown={down}
		onpointermove={move}
		onpointerup={up}
		onpointercancel={up}
	></div>

	<!-- home: a pale dot close to the sun. it opens the about page -->
	<a
		class="earth"
		style:pointer-events={gaS > 0.4 ? 'none' : undefined}
		href="/about"
		aria-label="home: about me"
		style:transform="translate({earthX}px, {earthY}px)"
		style:--size="{earthSize}px"
		onpointerenter={() => (earthHot = true)}
		onpointerleave={() => (earthHot = false)}
		onfocus={() => (earthHot = true)}
		onblur={() => (earthHot = false)}
	>
		<span class="ebody">
			<svg viewBox="0 0 80 80" fill="none" aria-hidden="true">
				<defs><clipPath id="clip-earth"><circle cx="40" cy="40" r="20" /></clipPath></defs>
				<circle class="edisc" cx="40" cy="40" r="20" />
				<g clip-path="url(#clip-earth)">
					<path class="emark" d="M24 30q8-6 14 1t10-2M30 47q9 5 18-1" />
					<g transform="rotate({towardSun(earthX, earthY)} 40 40)">
						<path class="shade" d={SHADE_D} />
						<path class="rim" d="M20.9 34.3A19.9 19.9 0 0 1 35.3 20.7" />
					</g>
				</g>
				<g class="sat" style:animation-duration="5s"><circle cx="66" cy="40" r="2" /></g>
				<g class="sat" style:animation-duration="13s">
					<path class="probe" d="M8 40h4M16 40h4M12 37.6h4v4.8h-4z" />
				</g>
			</svg>
		</span>
		<span class="elabel">home<span class="more"> / about</span></span>
	</a>

	{#each projects as project, i (project.slug)}
		{@const kind = kindOf(project)}
		<a
			class="planet"
			style:opacity={1 - gaS}
			style:pointer-events={gaS > 0.4 ? 'none' : undefined}
			style:--near={near[i]}
			style:--ls={ls}
			style:--mb={mb}
			class:active={active === i}
			class:land={landing === i}
			class:intent={!explore && active === i}
			href={`/projects/${project.slug}`}
			aria-label="{project.title}: {project.summary}"
			style:transform="translate({px(i)}px, {py(i)}px)"
			style:--planet="var({accentOf(project, i)})"
			style:--size="{sizeOf(i)}px"
			style:--i={i}
			onpointerenter={() => enter(i)}
			onpointerleave={() => leave(i)}
			onfocus={() => {
				enter(i);
				if (explore) flyTo(i);
			}}
			onblur={() => leave(i)}
			onclick={(ev) => click(ev, i)}
		>
			<span class="body">
				<svg viewBox="0 0 80 80" fill="none" aria-hidden="true">
					<defs>
						<clipPath id="clip-{project.slug}"><circle cx="40" cy="40" r="20" /></clipPath>
					</defs>
					<circle class="disc" cx="40" cy="40" r="20" />
					<g clip-path="url(#clip-{project.slug})">
						{#if kind === 'gem'}
							<!-- a cut gem: crown, girdle, pavilion -->
							<path class="mark" d="M20.9 34H59.1M20.9 34L40 59.5L59.1 34M30.5 34L40 59.5L49.5 34M40 34V59.5M30.5 34L35 20.6M49.5 34L45 20.6M40 34L35 20.6M40 34L45 20.6" />
						{:else if kind === 'clouds'}
							<!-- cloud bands drifting at different speeds -->
							<g class="clouds c1"><path d="M-40 29q10-4 20 0t20 0t20 0t20 0t20 0t20 0t20 0t20 0" /></g>
							<g class="clouds c2"><path d="M-40 40q10 4 20 0t20 0t20 0t20 0t20 0t20 0t20 0t20 0" /></g>
							<g class="clouds c3"><path d="M-40 51q10-3 20 0t20 0t20 0t20 0t20 0t20 0t20 0t20 0" /></g>
						{:else if kind === 'cookie'}
							<!-- the embossed cookie face -->
							<circle class="emboss" cx="40" cy="40" r="14" />
							<circle class="emboss fine" cx="40" cy="40" r="9" />
							<circle cx="40" cy="40" r="4.6" fill="var(--accent-cream)" />
						{:else if kind === 'dots'}
							<circle class="emboss" cx="40" cy="40" r="12" />
							<circle class="emboss fine" cx="40" cy="40" r="6.5" />
						{:else if kind === 'bands'}
							<path class="mark" d="M20.4 36H59.6M21.3 47H58.7" />
						{/if}
						<g transform="rotate({towardSun(px(i), py(i))} 40 40)">
							<path class="shade" d={SHADE_D} />
							<path class="rim" d="M20.9 34.3A19.9 19.9 0 0 1 35.3 20.7" />
						</g>
					</g>
					{#if kind === 'gem'}
						<path class="spark" d="M49.5 27v6M46.5 30h6" />
					{/if}
					{#if kind === 'ring'}
						<g transform="rotate(-18 40 40)">
							<ellipse class="ring-line" cx="40" cy="40" rx="34" ry="9" />
							<circle class="ringsat" r="1.9" />
						</g>
					{/if}
					{#each moonsOf(project) as m, k (k)}
						<g class="sat" style:animation-duration="{m.dur}s"><circle cx={40 + m.r} cy="40" r={m.s} /></g>
					{/each}
					<circle class="wait" cx="40" cy="40" r="28" pathLength="1" />
					<path class="brackets" d="M13 22V13H22M58 13H67V22M67 58V67H58M22 67H13V58" />
				</svg>
			</span>
			<span class="name">{project.title}</span>
			<span class="scan" aria-hidden="true">range {(Math.max(0, dist[i] - sizeOf(i)) / (380 * zs)).toFixed(2)} au</span>
		</a>
	{/each}

	<div class="map" class:show={explore} onpointerdown={(ev) => ev.stopPropagation()}>
		<span class="mkey">map [m]</span>
		<svg viewBox="0 0 150 {mapH}" onclick={mapClick} role="presentation">
			{#each projects as project, i (project.slug)}
				<ellipse class="mo" cx="75" cy={mapH / 2} rx={erx(i) * msc} ry={erx(i) * msc * RATIO} />
			{/each}
			<circle class="ms" cx="75" cy={mapH / 2} r="2.4" />
			{#each projects as project, i (project.slug)}
				<circle
					class="mp"
					cx={75 + Math.cos(mapAngles[i] ?? angles[i]) * erx(i) * msc}
					cy={mapH / 2 + Math.sin(mapAngles[i] ?? angles[i]) * erx(i) * msc * RATIO}
					r="2.6"
					style:--planet="var({accentOf(project, i)})"
				/>
				<circle
					class="mh"
					cx={75 + Math.cos(mapAngles[i] ?? angles[i]) * erx(i) * msc}
					cy={mapH / 2 + Math.sin(mapAngles[i] ?? angles[i]) * erx(i) * msc * RATIO}
					r="8"
					onclick={(ev) => {
						ev.stopPropagation();
						flyTo(i);
					}}
					role="presentation"
				/>
			{/each}
			<rect
				class="view"
				x={75 + (-cam.x / zs - W / (2 * zs)) * msc}
				y={mapH / 2 + (-cam.y / zs - H / (2 * zs)) * msc}
				width={(W / zs) * msc}
				height={(H / zs) * msc}
			/>
			{#if Math.abs(cam.x / zs) * msc > 75 || Math.abs(cam.y / zs) * msc > mapH / 2}
				<!-- you have drifted off the edge of this map: an arrow shows which way you are -->
				<path
					class="chev"
					d="M0 -4L3.4 3L-3.4 3Z"
					transform="translate({75 + Math.max(-70, Math.min(70, (-cam.x / zs) * msc))} {mapH / 2 + Math.max(-(mapH / 2 - 5), Math.min(mapH / 2 - 5, (-cam.y / zs) * msc))}) rotate({(Math.atan2(-cam.y, -cam.x) * 180) / Math.PI + 90})"
				/>
			{/if}
		</svg>
	</div>
	<p class="hint" class:show={explore}>{touch ? 'drag to drift / pinch to zoom / tap a planet twice' : 'drag to drift / scroll to zoom / space to warp / m for map'}</p>
	<p class="toast" class:show={toast} role="status">{toast}</p>

	<div class="zoomctl" class:show={explore} onpointerdown={(ev) => ev.stopPropagation()}>
		<div class="btns">
			<button type="button" aria-label="zoom in" onclick={() => zoomBy(1.3)}>+</button>
			<button type="button" aria-label="zoom out" onclick={() => zoomBy(1 / 1.3)}>&minus;</button>
		</div>
		<div class="scalebar" aria-hidden="true"><i></i><span>{zs >= 0.3 ? `${(100 / (380 * zs)).toFixed(2)} au` : `${Math.round(4000 / zs).toLocaleString()} ly`}</span></div>
	</div>

	<svg class="leader" class:show={explore && active >= 0 && !glide} width={W} height={H} aria-hidden="true">
		{#key shown}
			<line x1={lead.x1} y1={lead.y1} x2={lead.x2} y2={lead.y2} pathLength="1" />
		{/key}
		<circle cx={lead.x2} cy={lead.y2} r="2.6" />
	</svg>

	<div
		class="card"
		class:show={explore && active >= 0}
		style:transform="translate({card.x}px, {card.y}px)"
		style:transition={glide ? undefined : 'opacity 0.22s ease, border-color 0.4s ease'}
		style:--planet="var({accentOf(projects[shown], shown)})"
		bind:clientHeight={cardH}
		aria-hidden="true"
	>
		<i class="c tl"></i><i class="c tr"></i><i class="c bl"></i><i class="c br"></i>
		{#key shown}
			{#if projects[shown]}
				<div class="content">
					<div class="strip">
						<span>planet {two(shown + 1)} / {two(projects.length)}</span>
						<span class="state"><b></b>{projects[shown].status ?? (projects[shown].liveUrl ? 'live' : 'in the works')}</span>
					</div>
					<div class="shot">
						<PlaceholderFrame pattern={projects[shown].pattern} accent={accentOf(projects[shown], shown)} image={projects[shown].slides?.[0]?.image} />
						<span class="sweep"></span>
					</div>
					<h3>{projects[shown].title}</h3>
					<p class="summary">{projects[shown].summary}</p>
					<div class="chips">
						<span class="year">{projects[shown].year}</span>
						{#each projects[shown].stack as item, k (item)}
							<span style:--k={k}>{item}</span>
						{/each}
					</div>
					<p class="open"><span>{touch ? 'tap the planet again to land' : 'click the planet to land'}</span><Glyph glyph="->" /></p>
				</div>
			{/if}
		{/key}
	</div>
</div>

<GalaxyMap
	open={mapOpen && explore}
	core={{ x: SECRETS[0].x, y: SECRETS[0].y }}
	radius={GAL_R}
	secrets={SECRETS}
	{found}
	stars={systemsList.map((sys, n) => ({ name: sys.name, ...starPos(n) }))}
	current={sysIdx}
	{view}
	{heading}
	onclose={() => (mapOpen = false)}
	ongo={goTo}
	onstar={goStar}
/>

<style>
	.scene {
		position: relative;
		width: 100%;
		height: max(30rem, calc(100vh - var(--orbit-top, 11.5rem)));
		height: max(30rem, calc(100dvh - var(--orbit-top, 11.5rem)));
		overflow: clip;
		pointer-events: none;
	}

	/* home: the system is the page background */
	.scene.fill {
		position: fixed;
		inset: 0;
		height: auto;
		z-index: 0;
	}

	.orbits {
		position: absolute;
		inset: 0;
	}

	.orbit {
		fill: none;
		stroke: var(--surface-2);
		stroke-width: 1;
		stroke-dasharray: 1;
		stroke-dashoffset: 1;
		animation: draw 1.8s var(--d) cubic-bezier(0.22, 1, 0.36, 1) forwards;
		transition: stroke 0.5s ease;
	}

	/* in the open system the rings and names have to read clearly */
	.scene.explore .orbit {
		stroke: color-mix(in srgb, var(--ink-muted) 52%, var(--surface-2));
	}

	.scene.explore.has-active .orbit {
		stroke: color-mix(in srgb, var(--ink-muted) 28%, var(--surface-2));
	}

	.scene.explore .name {
		color: color-mix(in srgb, var(--ink-soft) calc(var(--lod, 1) * 100%), transparent);
	}

	.has-active .orbit {
		stroke: color-mix(in srgb, var(--surface-2) 70%, transparent);
	}

	/* the orbit of the hovered planet takes its colour */
	.has-active .orbit.hot {
		stroke: color-mix(in srgb, var(--planet) 55%, var(--surface-2));
	}

	.belt {
		fill: none;
		stroke: var(--ink-muted);
		stroke-width: 1.8;
		stroke-linecap: round;
		stroke-dasharray: 0.1 9;
		opacity: 0.45;
	}

	.sun {
		position: absolute;
		translate: -50% -50%;
		pointer-events: none;
		animation: fade 1s 0.1s backwards;
	}

	.sun svg {
		display: block;
		width: 100%;
		height: 100%;
		overflow: visible;
	}

	.sun .edge {
		stroke: var(--ink-strong);
		stroke-width: 1.1;
		vector-effect: non-scaling-stroke;
	}

	.sun .ring {
		stroke: var(--ink-soft);
		stroke-width: 1.3;
		stroke-linecap: round;
		stroke-dasharray: 0.1 3.2;
		transform-box: fill-box;
		transform-origin: center;
	}

	.sun .core {
		fill: var(--accent-cream);
	}

	.planet {
		position: absolute;
		left: 0;
		top: 0;
		display: block;
		width: 0;
		height: 0;
		pointer-events: auto;
		will-change: transform;
	}

	/* a roomy invisible hit area so planets are easy to catch while they drift */
	.planet::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		width: calc(var(--size) + 2.25rem);
		height: calc(var(--size) + 2.25rem);
		translate: -50% -50%;
		border-radius: 50%;
	}

	.body {
		position: absolute;
		left: 0;
		top: 0;
		width: calc(var(--size) * 2);
		height: calc(var(--size) * 2);
		translate: -50% -50%;
		border-radius: 50%;
		transition:
			scale 0.55s cubic-bezier(0.3, 1.4, 0.5, 1),
			opacity 0.4s ease;
		animation: appear 0.9s calc(0.45s + var(--i) * 0.14s) cubic-bezier(0.22, 1, 0.36, 1) backwards;
	}

	.body svg {
		display: block;
		width: 100%;
		height: 100%;
		overflow: visible;
	}

	.disc {
		fill: color-mix(in srgb, var(--planet) 90%, var(--surface-0));
	}

	.mark {
		stroke: var(--surface-0);
		stroke-opacity: 0.32;
		stroke-width: 1.5;
		stroke-linecap: round;
	}

	.ring-line {
		stroke: var(--planet);
		stroke-width: 1.5;
		opacity: 0.85;
	}

	.rim {
		fill: none;
		stroke: var(--ink-strong);
		stroke-width: 1.3;
		stroke-linecap: round;
		opacity: 0.6;
	}

	.probe {
		fill: none;
		stroke: var(--ink-strong);
		stroke-width: 1;
	}

	.ticks {
		fill: none;
		stroke: var(--ink-muted);
		stroke-width: 5;
		stroke-dasharray: 0.18 9.82;
		opacity: 0.45;
	}

	.olabel {
		font-family: var(--font-mono);
		font-size: 9.5px;
		fill: var(--ink-muted);
	}

	.beltwrap {
		position: absolute;
		inset: 0;
		pointer-events: none;
		transition: opacity 0.35s ease;
	}

	.scene.landing .beltwrap {
		opacity: 0 !important;
		transition-delay: 0.3s;
	}

	.shade {
		fill: var(--surface-0);
		opacity: 0.8;
	}

	.spark {
		stroke: var(--accent-cream);
		stroke-width: 1.1;
		stroke-linecap: round;
		transform-box: fill-box;
		transform-origin: center;
	}

	.clouds path {
		fill: none;
		stroke: var(--surface-0);
		stroke-opacity: 0.3;
		stroke-width: 1.5;
		stroke-linecap: round;
	}

	.emboss {
		fill: none;
		stroke: var(--surface-0);
		stroke-opacity: 0.45;
		stroke-width: 1.6;
		stroke-linecap: round;
		stroke-dasharray: 0.1 3.3;
	}

	.emboss.fine {
		stroke-dasharray: 0.1 2.6;
	}

	.ringsat {
		fill: var(--accent-cream);
		offset-path: path('M6 40a34 9 0 1 0 68 0a34 9 0 1 0 -68 0');
		offset-rotate: 0deg;
	}

	.sat circle {
		fill: var(--accent-cream);
	}

	.sat {
		transform-box: view-box;
		transform-origin: 40px 40px;
	}

	/* on the home view, hovering fills this ring; when it closes the system opens */
	.wait {
		fill: none;
		stroke: var(--ink-strong);
		stroke-width: 1.1;
		stroke-linecap: round;
		stroke-dasharray: 1;
		stroke-dashoffset: 1;
		transform: rotate(-90deg);
		transform-origin: 40px 40px;
		transition: stroke-dashoffset 0.35s ease;
	}

	.planet.intent .wait {
		stroke-dashoffset: 0;
		transition-duration: 1.1s;
		transition-timing-function: linear;
	}

	.name {
		position: absolute;
		left: 0;
		top: calc(var(--size) / 2 + 0.7rem);
		translate: -50% 0;
		white-space: nowrap;
		font-family: var(--font-mono);
		font-size: 0.82rem;
		color: var(--ink-muted);
		transition:
			opacity 0.35s ease,
			color 0.35s ease;
		animation: fade 0.8s calc(0.9s + var(--i) * 0.14s) backwards;
	}

	.planet.active .body {
		scale: 1.22;
	}

	.planet.active .name {
		color: var(--ink-base);
	}

	.has-active .planet:not(.active) .body,
	.has-active .planet:not(.active) .name {
		opacity: 0.4;
	}

	/* in the full system the card replaces the label */
	.explore .planet.active .name {
		opacity: 0;
	}

	.planet:focus-visible {
		outline: none;
	}

	.planet:focus-visible .body {
		outline: 1px solid var(--ink-muted);
		outline-offset: calc(var(--size) * -0.5 + -0.4rem);
	}


	.drag {
		position: absolute;
		inset: 0;
		touch-action: none;
	}

	.drag.on {
		pointer-events: auto;
	}

	/* the scan: corner brackets close in and a range readout fades up as the ship nears */
	.brackets {
		fill: none;
		stroke: var(--ink-soft);
		stroke-width: 1.1;
		stroke-linecap: round;
		stroke-linejoin: round;
		opacity: calc(var(--near, 0) * 0.9);
		transform-box: view-box;
		transform-origin: 40px 40px;
		scale: calc(1.5 - 0.5 * var(--near, 0));
	}

	.scan {
		position: absolute;
		left: calc(var(--size) * 0.5 + 1rem);
		top: calc(var(--size) * -0.5 - 0.6rem);
		white-space: nowrap;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		color: var(--ink-muted);
		opacity: calc(var(--near, 0) * var(--lod, 1) * 1.1);
		pointer-events: none;
	}

	.scene:not(.explore) .scan,
	.scene:not(.explore) .brackets,
	.planet.active .scan,
	.planet.active .brackets {
		opacity: 0;
	}

	.mkey {
		position: absolute;
		right: 0;
		bottom: calc(100% + 0.35rem);
		font-family: var(--font-mono);
		font-size: 0.7rem;
		color: var(--ink-muted);
	}

	.map svg:hover {
		background: var(--surface-1);
	}

	.toast {
		position: absolute;
		left: 50%;
		bottom: 3.4rem;
		margin: 0;
		padding: 0.45rem 0.9rem;
		translate: -50% 0.6rem;
		border: 1px solid var(--surface-2);
		background: var(--surface-1);
		font-family: var(--font-mono);
		font-size: 0.8rem;
		color: var(--ink-strong);
		white-space: nowrap;
		opacity: 0;
		pointer-events: none;
		transition:
			opacity 0.4s ease,
			translate 0.5s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.toast.show {
		opacity: 1;
		translate: -50% 0;
	}

	/* before the page is measured everything would sit in the corner, so stay hidden */
	.scene:not(.ready) {
		visibility: hidden;
	}

	.scene {
		transition: opacity 0.4s ease;
	}

	.scene:not(.ready) {
		opacity: 0;
	}

	/* touch: the panel docks to the bottom of the screen */
	.scene.touch .card {
		transform: none !important;
		top: auto;
		left: 50%;
		bottom: 4.5rem;
		translate: -50% 0;
		max-width: calc(100% - 1.5rem);
	}

	.scene.touch .leader,
	.scene.touch .scan,
	.scene.touch .olabel {
		display: none;
	}

	/* the docked panel takes the bottom of the screen, so the controls step aside */
	.scene.touch.has-active .map,
	.scene.touch.has-active .zoomctl {
		opacity: 0;
		pointer-events: none;
	}

	@media (max-width: 640px) {
		.card .shot,
		.card .summary {
			display: none;
		}

		.scene.fill:not(.explore) {
			opacity: 0.55;
		}

		.map {
			width: 104px !important;
			right: 0.75rem !important;
			bottom: 4rem !important;
		}

		.zoomctl {
			left: 0.75rem !important;
			bottom: 4rem !important;
		}

		.mkey,
		.hint {
			display: none;
		}
	}

	.map {
		position: absolute;
		right: 1.5rem;
		bottom: 1.5rem;
		z-index: 3;
		width: 150px;
		background: color-mix(in srgb, var(--surface-1) 88%, transparent);
		border: 1px solid var(--surface-2);
		opacity: 0;
		translate: 0 0.6rem;
		pointer-events: none;
		transition:
			opacity 0.5s ease,
			translate 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.map.show {
		opacity: 1;
		translate: 0 0;
		pointer-events: auto;
		transition-delay: 0.7s;
	}

	.map svg {
		display: block;
		width: 100%;
		height: auto;
		overflow: hidden;
	}

	.mo {
		fill: none;
		stroke: var(--surface-2);
		stroke-width: 0.8;
	}

	.ms {
		fill: var(--accent-cream);
	}

	.mp {
		fill: var(--planet);
	}

	.mh {
		fill: transparent;
		pointer-events: all;
	}

	.view {
		fill: none;
		stroke: var(--ink-muted);
		stroke-width: 0.9;
	}

	.hint {
		position: absolute;
		left: 50%;
		bottom: 1.25rem;
		margin: 0;
		translate: -50% 0.5rem;
		font-family: var(--font-mono);
		font-size: 0.85rem;
		color: var(--ink-muted);
		opacity: 0;
		pointer-events: none;
		transition:
			opacity 0.5s ease,
			translate 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.hint.show {
		opacity: 1;
		translate: -50% 0;
		transition-delay: 1s;
	}

	.secret {
		position: absolute;
		width: 0;
		height: 0;
		opacity: var(--vis, 0);
		pointer-events: none;
	}

	.secret svg {
		position: absolute;
		left: -170px;
		top: -50px;
		width: 340px;
		height: 100px;
		overflow: visible;
	}

	.jr {
		fill: none;
		stroke: var(--ink-muted);
		stroke-width: 1;
		opacity: 0.55;
	}

	.jr.dash {
		stroke-dasharray: 2 5;
		stroke-linecap: round;
	}

	.jd {
		fill: color-mix(in srgb, var(--accent-amber) 85%, var(--surface-0));
	}

	.jmark {
		stroke: var(--surface-0);
		stroke-opacity: 0.3;
		stroke-width: 1.4;
		stroke-linecap: round;
	}

	.secret.pl svg,
	.secret.qs svg {
		left: -60px;
		top: -60px;
		width: 120px;
		height: 120px;
	}

	.pbeam path {
		fill: none;
		stroke: var(--accent-cream);
		stroke-width: 1.3;
		stroke-linecap: round;
		opacity: 0.55;
	}

	.pbeam {
		transform-box: view-box;
		transform-origin: 60px 60px;
	}

	.pring {
		fill: none;
		stroke: var(--ink-muted);
		stroke-width: 1;
	}

	.pcore {
		fill: var(--ink-strong);
	}

	.qh {
		fill: none;
		stroke: var(--accent-clay);
		stroke-width: 1.2;
		stroke-dasharray: 0.1 4.4;
		stroke-linecap: round;
		opacity: 0.8;
		transform-box: view-box;
		transform-origin: 60px 60px;
	}

	.qh2 {
		fill: none;
		stroke: var(--accent-clay);
		stroke-width: 1;
		opacity: 0.5;
	}

	.qcore {
		fill: var(--surface-0);
		stroke: var(--accent-clay);
		stroke-width: 1.4;
	}

	.plcap {
		left: 3.4rem;
		top: -1.5rem;
	}

	.qscap {
		left: 4.2rem;
		top: -1.5rem;
	}

	/* other systems on the galaxy map */
	.gstar {
		position: absolute;
		z-index: 3;
		width: 0;
		height: 0;
		opacity: var(--g, 0);
	}

	.gstar i {
		position: absolute;
		left: 0;
		top: 0;
		width: 11px;
		height: 11px;
		translate: -50% -50%;
		border: 1px solid var(--ink-soft);
		border-radius: 50%;
		background: var(--accent-cream);
		transition: scale 0.4s cubic-bezier(0.3, 1.4, 0.5, 1);
	}

	.gstar span,
	.starlabel {
		position: absolute;
		left: 0;
		top: 14px;
		translate: -50% 0;
		white-space: nowrap;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		color: var(--ink-muted);
		transition: color 0.3s ease;
	}

	.starlabel {
		translate: -50% 0;
		margin-top: 0.4rem;
		pointer-events: none;
	}

	.gstar:hover i,
	.gstar:focus-visible i {
		scale: 1.5;
	}

	.gstar:hover span,
	.gstar:focus-visible span {
		color: var(--ink-strong);
	}

	@media (prefers-reduced-motion: no-preference) {
		.pbeam {
			animation: turn 2.2s linear infinite;
		}

		.pcore {
			animation: flash 1.337s ease-in-out infinite;
		}

		.qh {
			animation: turn 40s linear infinite;
		}
	}

	@keyframes flash {
		50% {
			opacity: 0.35;
		}
	}

	.cap {
		position: absolute;
		width: 15rem;
		padding: 0.6rem 0.8rem 0.7rem;
		background: color-mix(in srgb, var(--surface-0) 82%, transparent);
		border: 1px solid var(--surface-2);
		font-family: var(--font-mono);
		transition: opacity 0.3s ease;
	}

	.bhcap {
		left: 4.2rem;
		top: -1.6rem;
	}

	.jbcap {
		left: -7.5rem;
		top: 4.4rem;
	}

	.cap p {
		margin: 0;
	}

	.cap .t {
		font-size: 0.85rem;
		color: var(--ink-base);
		margin-bottom: 0.3rem;
	}

	.cap .b {
		font-size: 0.72rem;
		line-height: 1.55;
		color: var(--ink-soft);
	}

	.scene.landing .secret {
		opacity: 0;
	}

	/* the landing: the chosen planet swells until it is the whole screen, everything else steps aside */
	.planet.land {
		z-index: 5;
		will-change: auto; /* keep it crisp as it swells */
	}

	.scene.landing {
		overflow: visible;
	}

	.scene.landing .planet.land .body {
		scale: var(--ls);
		opacity: 1;
		transition: none; /* the loop drives it every frame */
		/* motion blur: divided by the scale, because a filter is scaled along with the element */
		filter: blur(calc(var(--mb, 0) * 0.7px / var(--ls, 1)));
	}

	.scene.landing .orbits,
	.scene.landing .sun,
	.scene.landing .planet:not(.land) .body {
		filter: blur(calc(var(--mb, 0) * 1px));
	}

	.scene.landing .planet.land .name,
	.scene.landing .planet.land .scan,
	.scene.landing .planet.land .brackets {
		opacity: 0;
	}

	.scene.landing .planet:not(.land) .body,
	.scene.landing .planet:not(.land) .name {
		opacity: 0;
		transition: opacity 0.35s ease 0.3s;
	}

	.orbits,
	.sun {
		transition: opacity 0.4s ease;
	}

	.orbits {
		opacity: var(--sys, 1);
	}

	.scene.landing .orbits,
	.scene.landing .sun,
	.scene.landing .map,
	.scene.landing .hint,
	.scene.landing .card {
		opacity: 0;
		transition: opacity 0.35s ease;
	}

	.scene.landing .orbits,
	.scene.landing .sun {
		transition: opacity 0.4s ease 0.3s;
	}

	/* home: the pale dot near the sun */
	.earth {
		position: absolute;
		left: 0;
		top: 0;
		z-index: 2;
		display: block;
		width: 0;
		height: 0;
		pointer-events: auto;
		will-change: transform;
		transition: opacity 0.4s ease;
	}

	.earth::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		width: calc(var(--size) + 2rem);
		height: calc(var(--size) + 2rem);
		translate: -50% -50%;
		border-radius: 50%;
	}

	.ebody {
		position: absolute;
		left: 0;
		top: 0;
		width: calc(var(--size) * 2);
		height: calc(var(--size) * 2);
		translate: -50% -50%;
		border-radius: 50%;
		transition: scale 0.5s cubic-bezier(0.3, 1.4, 0.5, 1);
		animation: appear 0.9s 0.3s cubic-bezier(0.22, 1, 0.36, 1) backwards;
	}

	.ebody svg {
		display: block;
		width: 100%;
		height: 100%;
		overflow: visible;
	}

	.edisc {
		fill: color-mix(in srgb, var(--accent-sky) 55%, var(--ink-strong));
	}

	.emark {
		fill: none;
		stroke: var(--surface-0);
		stroke-opacity: 0.28;
		stroke-width: 1.5;
		stroke-linecap: round;
	}

	.earth:hover .ebody,
	.earth:focus-visible .ebody {
		scale: 1.45;
	}

	.earth:focus-visible {
		outline: none;
	}

	.elabel {
		position: absolute;
		left: 0;
		top: calc(var(--size) / 2 + 0.55rem);
		translate: -50% 0;
		white-space: nowrap;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		color: var(--ink-muted);
		transition: color 0.35s ease;
	}

	.elabel .more {
		opacity: 0;
		transition: opacity 0.35s ease;
	}

	.earth:hover .elabel,
	.earth:focus-visible .elabel {
		color: var(--ink-strong);
	}

	.earth:hover .elabel .more,
	.earth:focus-visible .elabel .more {
		opacity: 1;
	}

	.earth {
		opacity: var(--sys, 1);
	}

	.has-active .earth {
		opacity: calc(0.4 * var(--sys, 1));
	}

	.scene.landing .earth {
		opacity: 0;
	}

	.secret svg {
		scale: var(--z, 1);
	}

	/* zoom controls and the scale bar */
	.zoomctl {
		position: absolute;
		left: 1.5rem;
		bottom: 1.5rem;
		z-index: 3;
		opacity: 0;
		translate: 0 0.6rem;
		pointer-events: none;
		transition:
			opacity 0.5s ease,
			translate 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.zoomctl.show {
		opacity: 1;
		translate: 0 0;
		pointer-events: auto;
		transition-delay: 0.8s;
	}

	.zoomctl .btns {
		display: flex;
		margin-bottom: 0.9rem;
	}

	.zoomctl button {
		width: 2.1rem;
		height: 2.1rem;
		border: 1px solid var(--surface-2);
		background: color-mix(in srgb, var(--surface-1) 88%, transparent);
		font-family: var(--font-mono);
		font-size: 1.1rem;
		line-height: 1;
		color: var(--ink-soft);
		transition:
			color 0.3s ease,
			border-color 0.3s ease,
			scale 0.2s ease;
	}

	.zoomctl button + button {
		margin-left: -1px;
	}

	.zoomctl button:hover,
	.zoomctl button:focus-visible {
		color: var(--ink-strong);
		border-color: var(--ink-muted);
	}

	.zoomctl button:active {
		scale: 0.92;
	}

	.scalebar i {
		display: block;
		width: 100px;
		height: 6px;
		border: 1px solid var(--ink-muted);
		border-top: none;
	}

	.scalebar span {
		display: block;
		margin-top: 0.3rem;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		color: var(--ink-muted);
	}

	.chev {
		fill: var(--accent-cream);
	}

	.scene.landing .zoomctl {
		opacity: 0;
	}

	.leader {
		position: absolute;
		inset: 0;
		pointer-events: none;
		opacity: 0;
		transition: opacity 0.2s ease;
	}

	.leader.show {
		opacity: 1;
	}

	.leader line {
		stroke: var(--ink-soft);
		stroke-width: 1;
		stroke-dasharray: 1;
		animation: draw-in 0.35s cubic-bezier(0.22, 1, 0.36, 1) backwards;
	}

	.leader circle {
		fill: var(--ink-strong);
	}

	.card {
		position: absolute;
		left: 0;
		top: 0;
		z-index: 4;
		width: 19rem;
		padding: 0.7rem 0.8rem 0.8rem;
		background: color-mix(in srgb, var(--surface-1) 96%, transparent);
		border: 1px solid color-mix(in srgb, var(--planet) 30%, var(--surface-2));
		opacity: 0;
		pointer-events: none;
		transition:
			transform 0.6s cubic-bezier(0.22, 1, 0.36, 1),
			opacity 0.22s ease,
			border-color 0.4s ease;
	}

	.card.show {
		opacity: 1;
	}

	/* corner brackets, the same language as the scan on the planets */
	.c {
		position: absolute;
		width: 11px;
		height: 11px;
		border: 0 solid var(--planet);
		translate: 0 0;
		transition: translate 0.45s cubic-bezier(0.3, 1.5, 0.5, 1);
	}

	.tl { left: -5px; top: -5px; border-width: 1.5px 0 0 1.5px; translate: 7px 7px; }
	.tr { right: -5px; top: -5px; border-width: 1.5px 1.5px 0 0; translate: -7px 7px; }
	.bl { left: -5px; bottom: -5px; border-width: 0 0 1.5px 1.5px; translate: 7px -7px; }
	.br { right: -5px; bottom: -5px; border-width: 0 1.5px 1.5px 0; translate: -7px -7px; }

	.card.show .c {
		translate: 0 0;
	}

	.strip {
		display: flex;
		justify-content: space-between;
		gap: 0.5rem;
		padding-bottom: 0.55rem;
		font-family: var(--font-mono);
		font-size: 0.7rem;
		color: var(--ink-muted);
	}

	.state {
		display: flex;
		align-items: center;
		gap: 0.45em;
		color: var(--ink-soft);
	}

	.state b {
		width: 5px;
		height: 5px;
		border-radius: 50%;
		background: var(--planet);
		animation: flash 1.6s ease-in-out infinite;
	}

	.shot {
		position: relative;
		overflow: hidden;
		animation: swap 0.4s cubic-bezier(0.22, 1, 0.36, 1) both;
	}

	/* one pass of a scan line over the preview */
	.sweep {
		position: absolute;
		left: 0;
		right: 0;
		top: 0;
		height: 1px;
		background: var(--ink-strong);
		opacity: 0;
		animation: sweep 0.7s 0.1s ease-in-out;
	}

	.card h3 {
		margin: 0.75rem 0 0.3rem;
		font-size: 1.4rem;
		animation: type 0.4s steps(16, end) backwards;
	}

	.summary {
		margin: 0 0 0.75rem;
		font-size: 0.88rem;
		line-height: 1.45;
		color: var(--ink-soft);
		animation: swap 0.35s 0.08s cubic-bezier(0.22, 1, 0.36, 1) backwards;
	}

	.chips {
		display: flex;
		flex-wrap: wrap;
		gap: 0.3rem;
		font-family: var(--font-mono);
		font-size: 0.68rem;
	}

	.chips span {
		padding: 0.12rem 0.4rem;
		border: 1px solid var(--surface-2);
		color: var(--ink-soft);
		animation: swap 0.3s calc(0.12s + var(--k, 0) * 0.04s) cubic-bezier(0.22, 1, 0.36, 1) backwards;
	}

	.chips .year {
		border-color: color-mix(in srgb, var(--planet) 55%, var(--surface-2));
		color: var(--ink-strong);
	}

	.open {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin: 0.75rem 0 0;
		padding-top: 0.6rem;
		border-top: 1px solid var(--surface-2);
		font-family: var(--font-mono);
		font-size: 0.74rem;
		color: var(--ink-strong);
	}

	@keyframes draw-in {
		from {
			stroke-dashoffset: 1;
		}
		to {
			stroke-dashoffset: 0;
		}
	}

	@keyframes type {
		from {
			clip-path: inset(0 100% 0 0);
		}
		to {
			clip-path: inset(0 0 0 0);
		}
	}

	@keyframes sweep {
		0% {
			top: 0;
			opacity: 0.8;
		}
		100% {
			top: 100%;
			opacity: 0;
		}
	}

	@keyframes swap {
		from {
			opacity: 0;
			transform: translateY(0.4rem);
		}
	}

	.scene.landing .leader {
		opacity: 0;
	}

	@media (prefers-reduced-motion: no-preference) {
		.sun .ring {
			animation: turn 90s linear infinite;
		}

		.sat {
			animation: turn 7s linear infinite;
		}

		.spark {
			animation: sparkle 5s ease-in-out infinite;
		}

		.clouds.c1 {
			animation: slide 7s linear infinite;
		}

		.clouds.c2 {
			animation: slide 11s linear infinite;
		}

		.clouds.c3 {
			animation: slide 16s linear infinite;
		}

		.ringsat {
			animation: runring 8s linear infinite;
		}

		.belt {
			animation: drift 80s linear infinite;
		}

	}

	@keyframes draw {
		to {
			stroke-dashoffset: 0;
		}
	}

	@keyframes appear {
		from {
			opacity: 0;
			scale: 0.4;
		}
	}

	@keyframes fade {
		from {
			opacity: 0;
		}
	}


	@keyframes slide {
		to {
			transform: translateX(40px);
		}
	}

	@keyframes sparkle {
		0%,
		70%,
		100% {
			opacity: 0;
			transform: scale(0.3) rotate(0deg);
		}
		82% {
			opacity: 1;
			transform: scale(1) rotate(45deg);
		}
	}

	@keyframes runring {
		from {
			offset-distance: 0%;
		}
		to {
			offset-distance: 100%;
		}
	}

	@keyframes turn {
		to {
			transform: rotate(360deg);
		}
	}

	@keyframes drift {
		to {
			stroke-dashoffset: -900;
		}
	}
</style>
