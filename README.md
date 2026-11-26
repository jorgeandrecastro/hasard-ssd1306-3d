# hazard3-ssd1306-3d

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20or%20Apache--2.0-blue.svg)](https://opensource.org/licenses/MIT)
[![docs.rs](https://docs.rs/hazard3-ssd1306-3d/badge.svg)](https://docs.rs/hazard3-ssd1306-3d)

A `no_std` wireframe 3D engine for SSD1306 OLED displays (128×64), part of
[Hazard3](https://github.com/jorgeandrecastro/Hazard3), an async Rust framework
for embedded systems. It uses the Hazard3 SSD1306 graphics and driver crates
to render meshes to an OLED framebuffer and flush it asynchronously over I2C.

Zero allocation · No unsafe code · Integer-friendly

---

## Complete stack

```text
hazard3-ssd1306-3d          ← this crate (3D → 2D)
    ├── hazard3-ssd1306-graphics   (line, circle, triangle…)
    ├── embedded-vector            (Vec3)
    ├── embedded-matrix            (Matrix3x3 rotations)
    └── embedded-trig-f32          (sin, cos)
            ↓
    hazard3-ssd1306  (framebuffer · I2C · flush)
            ↓
    OLED SSD1306 128×64
```

---

## Installation

```toml
[dependencies]
hazard3-ssd1306-3d       = "0.2"
hazard3-ssd1306-graphics = "0.2"
embedded-vector          = "0.1"
hazard3-ssd1306-driver   = { package = "hazard3-ssd1306", version = "0.7" }
embedded-trig-f32        = "0.3"
embedded-hal-async       = "1.0"
```

Adjust the path to your checkout. The driver dependency is renamed to
`hazard3-ssd1306-driver` here so its Rust import is `hazard3_ssd1306_driver`.

### Time backend

The default `time-upstream` feature selects the upstream time backend. To select
the Hazard3 backend instead, disable default features and enable `time-hazard3`
on this crate. Enable the same backend on any direct graphics or driver
dependencies; the backends are mutually exclusive.

```toml
[dependencies]
hazard3-ssd1306-3d = { version = "0.2", default-features = false, features = ["time-hazard3"] }
hazard3-ssd1306-graphics = { version = "0.2", default-features = false, features = ["time-hazard3"] }
hazard3-ssd1306-driver = { package = "hazard3-ssd1306", version = "0.7", default-features = false }
```

**Known limitation:** `hazard3-ssd1306` 0.7.4 refers to the old
`embassy_time_riscv` crate name when this backend is enabled. A corrected driver
release is needed before the Hazard3 backend can be used.

---

## Quick start

```rust
use hazard3_ssd1306_3d::{cube, Camera, rotation_xyz};
use hazard3_ssd1306_driver::Ssd1306;
use hazard3_ssd1306_graphics::Graphics;
use embedded_hal_async::i2c::I2c;

async fn draw<I: I2c>(i2c: I, angle: f32) -> Result<(), I::Error> {
    let mut oled = Ssd1306::new(i2c, 0x3C);
    oled.init().await?;
    let cam = Camera::new(64.0, 32.0, 80.0);
    let mesh = cube(18.0);
    oled.clear();
    {
        let mut gfx = Graphics::new(&mut oled);
        let rot = rotation_xyz(angle, angle, angle);
        mesh.draw_wireframe(&mut gfx, &cam, &rot);
    }
    oled.flush().await
}
```

---

## API reference

### `Camera`

```rust
pub struct Camera { pub cx: f32, pub cy: f32, pub focal: f32 }
```

Projection center and focal length. The larger `focal` is, the less pronounced the perspective.

```rust
// Camera centered on a 128×64 screen, with a standard focal length
let cam = Camera::new(64.0, 32.0, 80.0);

// Project a point: None if it is behind the camera
let screen: Option<(i32, i32)> = cam.project(&v);
```

| `focal` | Visual effect |
|---------|-------------|
| 40      | Very wide angle, strong perspective |
| 80      | Standard, balanced |
| 150     | Nearly orthographic |

---

### Rotations

```rust
// Elementary rotations around each axis
let rx = rotation_x(angle);
let ry = rotation_y(angle);
let rz = rotation_z(angle);

// Combined rotation Rx · Ry · Rz (most common use)
let rot = rotation_xyz(ax, ay, az);
```

The matrices are [`Matrix3x3`](https://docs.rs/embedded-matrix) values and can be composed with `*`:

```rust
// Custom rotation: first Y, then Z
let rot = rotation_y(ay) * rotation_z(az);
```

---

### `transform`

```rust
pub fn transform(v: &Vec3, m: &Matrix3x3) -> Vec3
```

Applies a rotation to a `Vec3`. This is a free function because `embedded-vector` and `embedded-matrix` do not know about each other (the Rust orphan rule).

```rust
let v_world = transform(&Vec3::new(10.0, 0.0, 0.0), &rotation_y(angle));
```

---

### `Mesh<V, E>`

```rust
pub struct Mesh<const V: usize, const E: usize> {
    pub vertices: [Vec3; V],
    pub edges:    [Edge; E],
}
```

Sizes are known at compile time — no `Vec`, no heap allocation.

```rust
// Draw the complete wireframe in one line
mesh.draw_wireframe(&mut gfx, &cam, &rot);
```

**Built-in meshes:**

| Function | Vertices | Edges | Description |
|----------|---------|-------------|-------------|
| `cube(s)` | 8 | 12 | Cube, half-side length `s` |
| `pyramid(base, height)` | 5 | 8 | Square-based pyramid |
| `octahedron(r)` | 6 | 12 | Regular octahedron |
| `icosahedron(r)` | 12 | 30 | Icosahedron (golden ratio φ) |

```rust
let c = cube(18.0);
let p = pyramid(14.0, 28.0);
let o = octahedron(20.0);
let i = icosahedron(16.0);
```

---

### Custom mesh

```rust
use embedded_vector::Vec3;
use hazard3_ssd1306_3d::{Mesh, Edge};

// Tetrahedron: 4 vertices, 6 edges
let tetra: Mesh<4, 6> = Mesh {
    vertices: [
        Vec3::new( 0.0,  20.0,  0.0),
        Vec3::new(-18.0, -10.0, -10.0),
        Vec3::new( 18.0, -10.0, -10.0),
        Vec3::new(  0.0, -10.0,  18.0),
    ],
    edges: [
        Edge(0,1), Edge(0,2), Edge(0,3),
        Edge(1,2), Edge(2,3), Edge(3,1),
    ],
};
```

---

## Multi-object rotation

```rust
use hazard3_ssd1306_3d::{cube, pyramid, octahedron, icosahedron, rotation_xyz, Camera};
use hazard3_ssd1306_graphics::Graphics;
use embedded_trig_f32::consts::TAU;

// Initialize `oled` with the driver required by the graphics library.
const FRAMES_PER_SCENE: u32 = 60;

let cam    = Camera::new(64.0, 32.0, 80.0);
let cube_m = cube(18.0);
let pyr_m  = pyramid(14.0, 28.0);
let octa_m = octahedron(20.0);
let ico_m  = icosahedron(16.0);

let mut angle: f32 = 0.0;
let mut frame: u32 = 0;

loop {
    let scene = (frame / FRAMES_PER_SCENE) % 4;

    oled.clear();
    oled.draw_rect(0, 0, 128, 64, true);

    {
        let mut gfx = Graphics::new(&mut oled);
        let rot = rotation_xyz(angle * 0.7, angle, angle * 0.4);

        match scene {
            0 => cube_m.draw_wireframe(&mut gfx, &cam, &rot),
            1 => pyr_m.draw_wireframe(&mut gfx, &cam, &rot),
            2 => octa_m.draw_wireframe(&mut gfx, &cam, &rot),
            _ => ico_m.draw_wireframe(&mut gfx, &cam, &rot),
        }
    }

    oled.flush().await.unwrap();
    angle += 0.05;
    if angle > TAU { angle -= TAU; }
    frame = frame.wrapping_add(1);
    // Wait for the next frame using the application's timer.
}
```

---

## Internal architecture

```text
draw_wireframe()
    │
    ├── transform(v, rot)        embedded-vector × embedded-matrix
    │       └── Matrix3x3 · Vec3
    │
    ├── cam.project(v_world)     perspective projection f32 → (i32, i32)
    │       └── None if Z + focal ≤ 0 (camera clipping)
    │
    └── line(gfx, x0, y0, x1, y1, true)
            └── hazard3-ssd1306-graphics (integer-only Bresenham)
                    └── oled.draw_pixel()
                            └── SSD1306 framebuffer
```

---
## 🛡️ License

Licensed under either of:

    MIT license (http://opensource.org/licenses/MIT)

    Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

at your option.

## 🦅 About

Developed by Jorge Andre Castro.
