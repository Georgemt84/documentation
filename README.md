 Project Overview
Vision
Build a production-ready CLI weather application in Rust while mastering systems programming concepts and cloud deployment.

Why Rust?
Memory safety without garbage collection

Zero-cost abstractions

Excellent error handling

Growing ecosystem for CLI tools

Perfect for learning systems programming

Tech Stack
Component	Technology	Purpose
Language	Rust 2021 Edition	Core development
HTTP Client	Reqwest	API calls
Async Runtime	Tokio	Concurrent operations
CLI Parser	Clap v4	Command-line arguments
Serialization	Serde	JSON parsing
Error Handling	Anyhow + Thiserror	Robust error management
Testing	Built-in + Mockito	Unit & integration tests
Container	Docker	Packaging
Cloud	AWS ECS/GCP	Deployment
CI/CD	GitHub Actions	Automation
⚙️ Setup & Installation
Prerequisites
bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version
cargo --version

# Install additional tools
rustup component add clippy rustfmt
cargo install cargo-edit cargo-watch
Project Initialization
bash
# Create new project
cargo new weather-cli
cd weather-cli

# Add dependencies
cargo add tokio --features full
cargo add reqwest --features json
cargo add serde --features derive
cargo add clap --features derive
cargo add anyhow thiserror
cargo add dotenv
cargo add chrono
cargo add colored

# Development dependencies
cargo add --dev mockito
cargo add --dev criterion
🏗️ Code Architecture
Directory Structure
text
weather-cli/
├── src/
│   ├── main.rs                 # Entry point
│   ├── lib.rs                   # Library exports
│   ├── cli.rs                    # CLI argument parsing
│   ├── weather.rs                # Weather API logic
│   ├── config.rs                 # Configuration management
│   ├── error.rs                  # Custom error types
│   └── utils.rs                  # Helper functions
├── tests/
│   ├── integration_tests.rs
│   └── mock_server.rs
├── benches/
│   └── benchmark.rs
├── examples/
│   └── advanced_usage.rs
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── docker/
│   └── Dockerfile
├── docs/
│   └── api.md
├── Cargo.toml
├── Cargo.lock
├── .env.example
├── .gitignore
└── README.md
Core Modules
main.rs - Entry Point
rust
mod cli;
mod weather;
mod config;
mod error;
mod utils;

use clap::Parser;
use dotenv::dotenv;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    dotenv().ok();
    env_logger::init();
    
    let args = cli::Args::parse();
    
    match args.command {
        cli::Command::Current { city, units } => {
            let weather = weather::get_current_weather(&city, units).await?;
            println!("{}", weather.format());
        }
        cli::Command::Forecast { city, days, units } => {
            let forecast = weather::get_forecast(&city, days, units).await?;
            println!("{}", forecast.format());
        }
    }
    
    Ok(())
}
cli.rs - Argument Parsing
rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[clap(author, version, about, long_about = None)]
pub struct Args {
    #[clap(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    /// Get current weather for a city
    Current {
        /// Name of the city
        #[clap(short, long)]
        city: String,
        
        /// Units (metric/imperial)
        #[clap(short, long, default_value = "metric")]
        units: String,
    },
    /// Get weather forecast
    Forecast {
        /// Name of the city
        #[clap(short, long)]
        city: String,
        
        /// Number of days
        #[clap(short, long, default_value = "5")]
        days: u8,
        
        /// Units (metric/imperial)
        #[clap(short, long, default_value = "metric")]
        units: String,
    },
}
weather.rs - API Integration
rust
use serde::{Deserialize, Serialize};
use anyhow::Result;

#[derive(Debug, Serialize, Deserialize)]
pub struct WeatherResponse {
    pub name: String,
    pub main: Main,
    pub weather: Vec<Weather>,
    pub wind: Wind,
    pub dt: i64,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct Main {
    pub temp: f64,
    pub feels_like: f64,
    pub humidity: u8,
    pub pressure: u16,
}

pub async fn get_current_weather(city: &str, units: String) -> Result<WeatherResponse> {
    let api_key = std::env::var("OPENWEATHER_API_KEY")
        .expect("OPENWEATHER_API_KEY must be set");
    
    let url = format!(
        "https://api.openweathermap.org/data/2.5/weather?q={}&units={}&appid={}",
        city, units, api_key
    );
    
    let response = reqwest::get(&url).await?;
    
    if !response.status().is_success() {
        return Err(anyhow::anyhow!("API request failed: {}", response.status()));
    }
    
    let weather_data: WeatherResponse = response.json().await?;
    Ok(weather_data)
}
📔 Daily Logs
Week 1: Fundamentals (Feb 8-14, 2026)
Day 1: Project Setup ✅
Date: Feb 8, 2026

What I did:

Installed Rust via rustup

Created new project with cargo new

Set up Git repository

Added initial dependencies

Created project structure

Code Snippet:

rust
// First Rust program modification
fn main() {
    println!("🌤️ Weather CLI - Starting project...");
}

// Run with: cargo run
Challenges:

Understanding Cargo.toml vs Cargo.lock

Deciding which dependencies to use

Takeaways:

Cargo is amazing! Built-in build system and package manager

Rust's toolchain is well-integrated

Time spent: 2 hours

Day 2: Ownership & Borrowing ✅
Date: Feb 9, 2026

What I learned:

Ownership rules: each value has one owner

Borrowing with & and &mut

No garbage collector, but memory safe!

Practice Code:

rust
#[derive(Debug)]
struct City {
    name: String,
    population: u32,
}

fn display_city(city: &City) {
    println!("City: {}, Population: {}", city.name, city.population);
    // city is borrowed, not moved
}

fn main() {
    let city = City {
        name: String::from("Tokyo"),
        population: 37_400_000,
    };
    
    display_city(&city); // Borrowing
    println!("Still own city: {:?}", city); // Still works!
}
Challenges:

Understanding when to use & vs &mut

Fighting with the borrow checker initially

Lightbulb Moment:
The borrow checker isn't fighting me—it's helping me write safer code!

Time spent: 3 hours

Day 3: Error Handling ✅
Date: Feb 10, 2026

Implementation:

rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum WeatherError {
    #[error("API request failed: {0}")]
    ApiError(String),
    
    #[error("Failed to parse response: {0}")]
    ParseError(String),
    
    #[error("City '{0}' not found")]
    CityNotFound(String),
    
    #[error("Network error: {0}")]
    NetworkError(#[from] reqwest::Error),
}

pub type Result<T> = std::result::Result<T, WeatherError>;

// Using the custom error
pub async fn get_weather(city: &str) -> Result<WeatherResponse> {
    let response = reqwest::get(&format!("https://api.weather.com/{}", city))
        .await
        .map_err(|e| WeatherError::NetworkError(e))?;
    
    if response.status() == 404 {
        return Err(WeatherError::CityNotFound(city.to_string()));
    }
    
    Ok(response.json().await?)
}
Key Learning:

thiserror for library errors

anyhow for application errors

The ? operator is a game-changer

Time spent: 2.5 hours

Day 4: Structs & Enums ✅
Date: Feb 11, 2026

Implementation:

rust
#[derive(Debug)]
pub enum TemperatureUnit {
    Celsius,
    Fahrenheit,
    Kelvin,
}

impl TemperatureUnit {
    fn format_temp(&self, temp: f64) -> String {
        match self {
            TemperatureUnit::Celsius => format!("{:.1}°C", temp),
            TemperatureUnit::Fahrenheit => format!("{:.1}°F", temp),
            TemperatureUnit::Kelvin => format!("{:.1}K", temp),
        }
    }
}

pub struct WeatherDisplay {
    pub city: String,
    pub temperature: f64,
    pub unit: TemperatureUnit,
    pub condition: String,
    pub humidity: u8,
}

impl WeatherDisplay {
    pub fn new(city: String, temp: f64, unit: TemperatureUnit, condition: String, humidity: u8) -> Self {
        Self {
            city,
            temperature: temp,
            unit,
            condition,
            humidity,
        }
    }
    
    pub fn display(&self) {
        println!("🌍 Weather in {}", self.city);
        println!("🌡️ Temperature: {}", self.unit.format_temp(self.temperature));
        println!("☁️ Condition: {}", self.condition);
        println!("💧 Humidity: {}%", self.humidity);
    }
}
Takeaways:

Pattern matching with enums is powerful

Associated functions vs methods

Implementing Display trait for better output

Time spent: 2 hours

Day 5: CLI Implementation ✅
Date: Feb 12, 2026

Implementation with Clap:

rust
use clap::{Parser, Subcommand};
use colored::*;

#[derive(Parser)]
#[clap(author, version, about = "🌤️ A beautiful weather CLI tool", long_about = None)]
struct Cli {
    /// Enable verbose output
    #[clap(short, long)]
    verbose: bool,
    
    /// Output format (json or pretty)
    #[clap(short, long, default_value = "pretty")]
    format: String,
    
    #[clap(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Get current weather
    Now {
        /// City name
        city: String,
        
        /// Units: metric, imperial, or standard
        #[clap(short, long, default_value = "metric")]
        units: String,
    },
    
    /// Get weather forecast
    Forecast {
        /// City name
        city: String,
        
        /// Number of days (1-7)
        #[clap(short, long, default_value = "5")]
        days: usize,
    },
}
Cool Feature:
Added colored output for better UX

rust
println!("{}", "✓ Weather fetched successfully!".green());
println!("{}", "✗ Failed to fetch weather".red());
Time spent: 3 hours

Week 2: Building the Application (Feb 15-21, 2026)
Day 6: Async Programming 🚧
Date: Feb 13, 2026

Learning Tokio:

Async/await syntax

Spawning tasks

Joining multiple futures

Current Progress:

rust
// Implementing concurrent API calls
async fn fetch_multiple_cities(cities: Vec<String>) -> Result<Vec<WeatherResponse>> {
    let mut handles = vec![];
    
    for city in cities {
        let handle = tokio::spawn(async move {
            get_current_weather(&city, "metric".to_string()).await
        });
        handles.push(handle);
    }
    
    let mut results = vec![];
    for handle in handles {
        results.push(handle.await??);
    }
    
    Ok(results)
}
Time spent: 2 hours (ongoing)

Day 7: Testing & Debugging 🚧
Date: Feb 14, 2026

Testing Strategy:

rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_temperature_conversion() {
        let celsius = 25.0;
        let fahrenheit = celsius_to_fahrenheit(celsius);
        assert_eq!(fahrenheit, 77.0);
    }
    
    #[tokio::test]
    async fn test_api_error_handling() {
        let result = get_current_weather("InvalidCity123", "metric".to_string()).await;
        assert!(result.is_err());
    }
}

#[test]
fn test_weather_display_formatting() {
    let display = WeatherDisplay::new(
        "London".to_string(),
        15.5,
        TemperatureUnit::Celsius,
        "Cloudy".to_string(),
        75
    );
    
    let output = format!("{}", display);
    assert!(output.contains("15.5°C"));
}
Debugging Techniques:

Using dbg! macro

RUST_LOG=debug environment variable

Setting breakpoints in VSCode

🐛 Challenges & Solutions
Challenge 1: Fighting the Borrow Checker
Problem: Trying to use a value after moving it

rust
let city = String::from("Tokyo");
let weather = fetch_weather(city); // city moved here
println!("{}", city); // Error! city is moved
Solution: Use borrowing or clone

rust
let city = String::from("Tokyo");
let weather = fetch_weather(&city); // Borrow instead
println!("{}", city); // Works fine!
Challenge 2: Async Trait Methods
Problem: Can't have async methods in traits

rust
trait WeatherProvider {
    async fn fetch(&self) -> Result<Weather>; // Not allowed
}
Solution: Use async-trait crate

rust
use async_trait::async_trait;

#[async_trait]
trait WeatherProvider {
    async fn fetch(&self) -> Result<Weather>;
}
Challenge 3: Environment Variables
Problem: API keys in source code
Solution: Use dotenv crate

rust
dotenv().ok();
let api_key = env::var("API_KEY").expect("API_KEY must be set");
🧪 Testing & Debugging Guide
Unit Tests
bash
# Run all tests
cargo test

# Run specific test
cargo test test_temperature_conversion

# Run with output
cargo test -- --nocapture
Integration Tests
rust
// tests/integration_tests.rs
use weather_cli::weather;

#[tokio::test]
async fn test_end_to_end_weather_fetch() {
    let result = weather::get_current_weather("London", "metric".to_string()).await;
    assert!(result.is_ok());
}
Benchmarking
rust
// benches/benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn benchmark_weather_fetch(c: &mut Criterion) {
    c.bench_function("fetch london weather", |b| {
        b.iter(|| weather::get_current_weather(black_box("London"), "metric".to_string()))
    });
}

criterion_group!(benches, benchmark_weather_fetch);
criterion_main!(benches);
Debugging Setup
VS Code launch.json:

json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/target/debug/weather-cli",
            "args": ["--city", "London"],
            "cwd": "${workspaceFolder}"
        }
    ]
}
🚀 Deployment Guide
Local Release Build
bash
# Optimized build
cargo build --release

# Check binary size
ls -lh target/release/weather-cli

# Strip symbols (optional)
strip target/release/weather-cli
Docker Deployment
dockerfile
# Multi-stage build for smaller image
FROM rust:1.70-slim as builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bullseye-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/weather-cli /usr/local/bin/
ENTRYPOINT ["weather-cli"]
bash
# Build and run
docker build -t weather-cli .
docker run -e OPENWEATHER_API_KEY=your_key weather-cli --city "London"
GitHub Actions CI/CD
yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
      - run: cargo test
      - run: cargo clippy -- -D warnings
      - run: cargo fmt -- --check

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: cargo build --release
      - uses: actions/upload-artifact@v3
        with:
          name: weather-cli
          path: target/release/weather-cli
💡 Key Learnings
Rust Concepts Mastered
✅ Ownership and Borrowing
✅ Pattern Matching
✅ Error Handling with Result/Option
✅ Structs and Enums
✅ Traits and Generics
✅ Async/Await
✅ Module System
✅ Testing and Benchmarking

Best Practices Discovered
Use cargo check for quick validation

Clippy for linting (cargo clippy)

Rustfmt for consistent formatting

Documentation tests for examples

Feature flags for optional dependencies

Performance Optimizations
Release builds with LTO

Minimizing allocations

Using Cow for borrowed data

Parallel processing with rayon

Common Patterns
Newtype pattern for type safety

Builder pattern for complex objects

RAII for resource management

Type state for compile-time guarantees

📚 Resources
Official Documentation
The Rust Book

Rust by Example

Async Book

Rust API Guidelines

Crates Used
Tokio - Async runtime

Reqwest - HTTP client

Clap - CLI parser

Serde - Serialization

Anyhow - Error handling

Learning Resources
Rustlings - Interactive exercises

Exercism Rust Track

Rust Design Patterns

📊 Project Metrics
Metric	Value
Lines of Code	~850
Test Coverage	78%
Dependencies	12
Build Time (Debug)	15s
Build Time (Release)	45s
Binary Size (Release)	3.2MB
🎯 Next Steps
Short-term (Week 3)
Complete async implementation

Add caching with Redis

Implement more weather APIs

Reach 90% test coverage

Medium-term (Week 4)
Deploy to AWS ECS

Add metrics with Prometheus

Create web dashboard

Publish to crates.io

Long-term
Add machine learning for weather prediction

Mobile app with Rust backend

Contribute to Rust ecosystem

