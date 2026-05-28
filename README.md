# RETRIEVER - Spatial Search Engine for Robots

A spatial search engine that turns a Unitree Go2 robot dog into a physical search engine. Ask "Where's my water bottle?" and the robot navigates to it.

Built for the **DIMENSIONAL (DimOS) @ muShanghai: Robot Hackathon** (May 26-28, 2026).

## How It Works

1. **Memory Capture** - Robot continuously patrols and logs YOLO object detections with SLAM coordinates to Redis
2. **Query Parsing** - User asks in natural language, Gemini LLM extracts the target object
3. **Search Modes**:
   - **HISTORY**: Use last known location from memory
   - **PATROL**: Actively search if not in memory
4. **Navigation** - Robot walks to the object and highlights it with spotlight

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your:
# - Redis URL (Upstash)
# - Gemini API Key
# - DimOS robot endpoint (for hackathon)
```

### 3. Run the CLI

```bash
python cli.py
```

## Architecture

```
[YOLO Camera] → [DimOS Perception API] → [Memory Tracker] → [Redis]
                                                          ↓
[User Query] → [Gemini Query Parser] → [Redis Lookup] → [Navigation]
                                                          ↓
                                                [DimOS GoTo Command]
```

## Files

- `retriever.py` - Main search engine
- `memory_tracker.py` - Redis-based spatial memory
- `query_parser.py` - Gemini LLM query parsing
- `dimos_client.py` - DimOS robot API client
- `cli.py` - Command line interface

## Demo

```
retriever> find water bottle
✓ FOUND via HISTORY
  Object: water bottle
  Location: (12.50, 8.30)
  Last seen: 2026-05-28 14:32:15

I found your water bottle at (12.5, 8.3). Last seen 15 minutes ago. 
Navigating there now with the spotlight on.
```

## Hackathon Application

**100-Word Pitch:**

> For the "Agents" track, I am building Retriever: a spatial search engine for physical environments. While DimOS provides excellent native SLAM and YOLO capabilities, the robot lacks persistent object memory. Retriever bridges this gap. As the Unitree Go2 patrols, a background Python script continuously pairs live YOLO object detections with the robot's current SLAM coordinates, logging them into a fast Upstash Redis database. Users can then query a natural language interface ("Where did I leave my keys?"). The system queries the database for the exact X/Y coordinates and issues a DimOS navigation command, turning the robot into a physical search engine.

## License

MIT - Built for the muShanghai Robot Hackathon
