---
# try also 'default' to start simple
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
# background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Introduction to Embedded Rust
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 25min

selectable: true
fonts:
  mono: JetBrains Mono
---

# Introduction to Embedded Rust

For Hakka Bord Workshop

Christian Meusel (sirhcel)

<!--
<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>
-->

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---

# Public Service Announcement

* This is an introduction to embedded Rust on a microcontroller
* This is not an introduction to soldering
* The soldering part can be done at the blinkyparts assembly
* You can get help for this specific board at the Hakkatachy assembly

<img width="250" src="/c3nav-hakkaatachi.png" />

* I will link the slides from the self-organized session page afterwards

---
layout: section
---

# Hello World!

---

# Hello World on a Microcontroller

* I successfully solved my first exercises at [_Rust programming language: An
  absolute beginner
  workshop_](https://events.ccc.de/congress/2025/hub/de/event/detail/rust-programming-language-an-absolute-beginner-wor)
* How do I go embedded from here?
* Bear with me -- it's not that complicated
* We need
    * Some additional components for the already installed Rust toolchain
    * A "hello world" application for the microcontroller
    * We need to build this application for the microcontroller target 
    * We need to flash and run this application
* Profit!

---

# Hello World: Host Setup

* See [The Rust on ESP Book](https://docs.espressif.com/projects/rust/book/preface.html)
* Add sources for Rust's standard library and the code generation backend
  for the microcontroller target to your already installed Rust toolchain
    ```
    $ rustup toolchain install stable --component rust-src
    $ rustup target add riscv32imc-unknown-none-elf
    ```
* Install required tool for flashing and running firmware on the
  microcontroller
    ```
    $ cargo install espflash --locked
    $ cargo install esp-generate --locked
    ```

---

# Hello World: Application Project Setup

* There is some project setup required
* Get some help for that
    * Generate your starting point
        * With `esp-generate`
            ```
            $ esp-generate
            ```
        * Answer a bunch of questions
        * Get a fresh project generated accordingly
    * Or use an already setup project like the one from our firmware repository
        ```
        $ git clone https://github.com/hakkaatachi/hakkaa-firmware.git
        ```

---

# Hello World: Application Room Tour

```rust {all|4-6|1,10-11,23|12-13|15-17|19|21-22|all}
#[no_main]
/// ...

use esp_backtrace as _;
use esp_hal::clock::CpuClock;
use esp_hal::main;

// ...

#[main]
fn main() -> ! {
    // Initialize logging transport to see log output with espflash.
    esp_println::logger::init_logger_from_env();

    // Configure the hardware abstraction layer we are running on.
    let config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
    let _peripherals = esp_hal::init(config);

    log::info!("Hello world!");

    // We are required not to return when declaring our entry point with #[main].
    loop {}
}
```

---

# Hello World: Application Room Tour

* The previous slide did not show everything
* Some project configuration to disable a Rust feature conflicting with the
  hardware abstraction layer
    ```rust
    #![deny(
        clippy::mem_forget,
        reason = "mem::forget is generally not safe to do with esp_hal types, especially those \
        holding buffers for the duration of a data transfer."
    )]
    ```
* Some boilerplate code to play well with the bootloader
    ```rust
    // This creates a default app-descriptor required by the esp-idf bootloader.
    // For more information see: <https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/app_image_format.html#application-description>
    esp_bootloader_esp_idf::esp_app_desc!();
    ```
* Yes, there is a second stage bootloader running from flash on this tiny
  device

---

# Hello World: Running the Application

* With the existing project setup it is as simple as
    ```
    $ cargo run
    [...]
    INFO - Hello world!
    ```
* Profit!
* Under the hood
    * Cargo builds the application
    * Cargo invokes the runner configured in `.cargo/config.toml`
        ```toml
        [target.riscv32imc-unknown-none-elf]
        runner = "espflash flash --monitor --chip esp32c3"
        ```
    * The `--monitor` keeps `espflash` in monitor mode after flashing the
      application which reads and displays debug output from the device

---

# Start from Here

* You have everything you need for tinkering with Rust code on an ESP32-C3
* Start small
* Don't hesitate to ask
* You can find us at the Hakkaatachi assembly
* Or ask in our Matrix room [#hakkaatachi-39c3:matrix.org](https://matrix.to/#/#hakkaatachi-39c3:matrix.org)


---
layout: section
---

# Diving Deeper

---

# Rust on a Microcontroller

> It’s the little differences. A
lotta the same stuff we got on std,
they got there, but there they’re a
little different.

-- Vincent Vega

---

# Rust's std environment

* Calls itself the foundation of portable Rust software
* That what you usually find on your desktop OS
* Documentation at <https://doc.rust-lang.org/std/>
    * Basic data types
    * Dynamic memory allocation (`Box<T>`, ...)
    * Containers and collections (`Vec<T>`, ...)
    * Platform abstractions and I/O
        * Threading
        * Files
        * Networking
        * ...
* Backed by an operating system

---

# Rust's no_std environment

* The foundation of the foundation of portable Rust software
* That what you get without any dependencies
* Documentation at <https://doc.rust-lang.org/core/>
    * Basic data types
    * No heap allocation by default (optional through `alloc`)
    * No containers and collections
    * No platform abstractions
* Because there is no operating systen

---

# Is no_std any any good?

* I would say yes
* Allows to use the Rust language on microcontroller
    * Modern language
    * Strong typesystem
    * Memory safe
    * Support for async programming model

---

# Is there any comfort?

* More comfort though external crates
    * Custom memory allocator leverages `alloc` support
        * Either provide an implementation of [`GlobalAlloc`](https://doc.rust-lang.org/stable/std/alloc/trait.GlobalAlloc.html)
        * Or use [`libc_alloc`](https://docs.rs/libc_alloc/latest/libc_alloc/) as an adaptor to existing libc `malloc` and `free`
    * Static containers and collections with [`heapless`](https://docs.rs/heapless/latest/heapless/)
        ```rust
        use heapless::Vec;

        let items = Vec::<i32, 5>::new();
        items.push(42)?;
        assert_eq!(items.len(), 1);
        ```
    * Data storage in flash, filesystem on MMC, ...
    * Networking
    * ...

---

# What about platform abstractions?

* There are more typical interfaces than file systems
    * General purpose I/O pins (GPIO)
    * Inter IC bus (I²C)
    * Serial Peripheral Interface (SPI)
    * ...
* The [`embedded-hal`](https://docs.rs/embedded-hal/latest/embedded_hal/) crate provides abstractions for them
* The plattform support for your microcontroller implements them

---

# Platform abstraction example: OutputPin

* `embedded_hal::digital::OutputPin` provides common operations for a pin which can
  output a digital high or low signal
* Defines the common operations for such a pin
    ```rust
    pub enum PinState {
        Low,
        High,
    }

    pub trait OutputPin: ErrorType {
        // Required methods
        fn set_low(&mut self) -> Result<(), Self::Error>;
        fn set_high(&mut self) -> Result<(), Self::Error>;

        // Provided method
        fn set_state(&mut self, state: PinState) -> Result<(), Self::Error> { ... }
    }
    ```
* Initialization is implementation-specific
* Provided by implementation like platform hardware abstraction layer (HAL)

--- 

# Using platform abstractions: OutputPin on esp-hal

* Instantiating
    ```rust
    let hal_config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
    let peripherals = esp_hal::init(hal_config);

    let pin_config = CoutputConfig::default()
        .with_drive_mode(DriveMode::OpenDrain)
        .with_pull(Pull::None);
    let mut led = Output::new(peripherals.GPIO3, Level::High, pin_config);
    ```
* Using it like an `OutputPin`
    ```rust
    led.set_high();
    led.set_low();
    led.set_state(PinState::High);
    led.set_state(PinState::Low);
    ```
* But what about the `Result` returned by these operations?

---

# Excursion: Handling Result

* Setting/clearing a GPIO pin on an ESP32
    * Is setting/clearing a bit in a memory-mapped register
    * This operation cannot fail
* A regular error type would require explicit handling of the `Result`s
  returned by `OutputPin` operations, for example
    ```
    warning: unused `Result` that must be used
     --> src/lib.rs:7:5
      |
    7 |     set_low(3);
      |     ^^^^^^^^^^
      |
      = note: this `Result` may be an `Err` variant, which should be handled
      = note: `#[warn(unused_must_use)]` (part of `#[warn(unused)]`) on by default
    help: use `let _ = ...` to ignore the resulting value
    ```
---

# Excursion: Infallible operations

* Tedious work in this situation
* The special type `core::convert::Infallible` can be used as error type
  in this case
* The esp-hal does this like
    ```rust
    impl digital::ErrorType for Output<'_> {
        type Error = core::convert::Infallible;
    }
    ```
* Rust-compiler does not generate a warning when ignoring `Result` with
  error type `Infallible`

---

# Anatomy of an ESP32-C3 GPIO pin

<img width="450" src="/esp32-c3-gpio.png" />

---

# And which one is on?

* This depents on how you connect the LED
* There are different commonly used ways to control an LED from a microcontroller pin

<img width="400" src="/hakkaa-leds.png" />

---

# Switch abstraction

* Wouldn't it be great switch the LED just on an off?
* Abstract the GPIO output pin to a switch for the LED
* Done for the Hakkaa board with `LowActiveSwitch` in `src/switch.rs`
* Define a wrapper struct
    ```rust
    pub struct LowActiveSwitch<'a> {
        inner: Output<'a>,
    }
    ```

---

# Switch abstraction

* Provide instantating from an ouput pin and swithing operations
```rust {all|1,17|2-5|6-10|11-15|all}
impl<'a> LowActiveSwitch<'a> {    /// Creates a new `LowActiveSwitch` from the given output.
    pub fn new(output: Output<'a>) -> Self {
        Self { inner: output }
    }

    /// Turns the output on.
    pub fn switch_off(&mut self) {
        self.inner.set_high();
    }

    /// Turns the output off.
    pub fn switch_on(&mut self) {
        self.inner.set_low();
    }

    // ...
}
```

---

# Time on a microcontroller

* Microcontrollers count ticks
* Wall clock is for humans
* Abstractions like [`embassy-time`](https://docs.rs/embassy-time/latest/embassy_time/) bridge these worlds
    * Require a platform driver
    * Register ticks and provide human-friendly measure of time like
    * esp-hal provides support for embassy and embassy-time

---

# Time on an ESP32-C3 with embassy-time

* Initialization with a system timer as tick source
    ```rust
    use esp_hal::clock::CpuClock;
    use esp_hal::timer::systimer::SystemTimer;

    let hal_config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
    let peripherals = esp_hal::init(hal_config);
    let timer = SystemTimer::new(peripherals.SYSTIMER);

    esp_hal_embassy::init(timer.alarm0);
    ```
* A delay with embassy-time
    ```rust
    use embassy_time::{Duration, Timer};

    Timer::after(Duration::from_millis(500)).await;
    ```
---

# Await! What?

* What was the `await` on the previous slide?
* This is async Rust
    * Lightweight tasks
    * `Future` as handle to a future result from an operation
    * While not ready, the scheduler/executor can run other tasks
    * Scheduling happens at `await` points
    * Sort of cooperative multitasking
* Compiler support
    * Future saves the state of the function at await point
    * Compiler generates the state machines to handle that
* Runtime support provides executor/scheduling

---
layout: section
---

# Blinky

---

# Blinky

* Seeing `Hello World!` from a microcontroller on your host requires quite some
  parts along the way to play nice
* This is almost no effort with an ESP32
* Can be cumbersome on other devices
* Therefor the 'hello world' for embedded folks is blinking an LED
* Typically called Blinky

---

# Blinky for the Hakkaa board

```rust {all|1-4|6|8-9,20|10|11|12|14-19|15-16|17-18|all}
use embassy_executor::Spawner;
use embassy_time::{Duration, Timer};
use esp_backtrace as _;
use hakkaa::board::Board;

esp_bootloader_esp_idf::esp_app_desc!()

#[esp_hal_embassy::main]
async fn main(_spawner: Spawner) -> ! {
    let board = Board::init();
    let t1 = Duration::from_millis(500);
    let [mut d1, ..] = board.storey_leds;

    loop {
        d1.switch_on();
        Timer::after(t1).await;
        d1.switch_off();
        Timer::after(t1).await;
    }
}
```

---
layout: section
---

# Have fun!

---

# Read the fine manuals

* Most Rust crates provide documentation on <https://docs.rs>
* Rust's core library is documented at <https://doc.rust-lang.org/core/>
* To build and open documentation for a local crate run
    ```
    $ cargo doc --open
    ```

---

# Have fun!

* Try small steps
* Don't hesitate to ask
* Find us at the Hakkaatachi assembly
* Join our Matrix room [#hakkaatachi-39c3:matrix.org](https://matrix.to/#/#hakkaatachi-39c3:matrix.org)
* Explore the Rust Embedded community
    * <https://rust-lang.org/what/embedded/>
    * <https://github.com/rust-embedded>

<img width="200" src="/c3hub-sos-introduction.svg" />
