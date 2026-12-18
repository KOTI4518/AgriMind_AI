# Smart_AI_Agri_Tech

# AgriMind AI

## Agentic AI-Powered Precision Agriculture Platform

**Project blueprint, learning roadmap, practical assignments,
architecture, implementation plan, governance and approval design**

**Version:** 1.0\
**Date:** 18 December 2026\
**Status:** Learning and prototype blueprint

------------------------------------------------------------------------

## 1. Executive summary

AgriMind AI is a modular, agentic-AI-powered precision agriculture
platform. It brings together agricultural data, IoT sensors, weather
services, satellite and drone imagery, machine-learning models, agronomy
knowledge and farm operations.

The platform is designed to help a farmer or agronomist:

-   Monitor soil, weather, crops, water and farm equipment.
-   Detect anomalies and identify potential crop stress or disease.
-   Generate evidence-backed irrigation, nutrient and inspection
    recommendations.
-   Coordinate specialist AI agents through a farm-supervisor agent.
-   Simulate farm decisions before taking physical actions.
-   Route actions through deterministic safety checks and human
    approval.
-   Track outcomes, costs, water use and operational performance.

The project should be developed in stages: **software simulation →
digital-twin simulation → hardware-in-the-loop → supervised field pilot
→ carefully governed production deployment**.

The LLM is an orchestration and reasoning component, not the ultimate
authority for agronomic calculations or physical safety. Validated
rules, models, equipment interlocks and qualified human operators remain
responsible for safety-critical decisions.

## 2. Project vision and objectives

### Vision

Build an extensible smart-farm operating system that can coordinate
multiple AI agents and connected agricultural systems while keeping
farmers and qualified experts in control.

### Objectives

1.  Develop practical expertise in Agentic AI, IoT, ML, GIS and cloud
    engineering.
2.  Build a working multi-agent agriculture prototype.
3.  Demonstrate soil and weather monitoring using simulated sensors.
4.  Build a safe irrigation decision-support workflow.
5.  Add crop-health, pest, nutrient, drone and machinery capabilities
    incrementally.
6.  Create a digital twin for plots, devices, water infrastructure and
    operations.
7.  Evaluate accuracy, reliability, safety, cost and measurable farm
    outcomes.
8.  Prepare the architecture for future deployment on a real farm.

### Initial scope

Start with a small virtual farm:

  -----------------------------------------------------------------------
  Item                                                     Initial target
  ------------------------------ ----------------------------------------
  Farms                                                                 1

  Plots/zones                                                           3

  Virtual sensors                                                      10

  Initial agents                                                        3

  Main workflow                    Soil + weather → irrigation proposal →
                                                    validation → approval

  Initial model provider          Gemini API or another accessible hosted
                                                                    model

  Agent framework                                              Google ADK

  Backend                                                Python + FastAPI

  Database                                                     PostgreSQL

  Messaging                                              MQTT / Mosquitto

  RAG                                                            pgvector

  Dashboard                               Grafana initially; web UI later
  -----------------------------------------------------------------------

These are prototype targets, not production capacity limits.

## 3. System architecture

``` mermaid
flowchart TB
    U[Farmer / Agronomist / Operator] --> UI[Web or Mobile Dashboard]
    UI --> API[FastAPI Backend]
    API --> SUP[Farm Supervisor Agent]

    SUP --> SOIL[Soil Intelligence Agent]
    SUP --> WEATHER[Weather Intelligence Agent]
    SUP --> IRR[Irrigation Planning Agent]
    SUP --> RAG[Agronomy Knowledge Agent]

    SOIL --> DATA[Farm Data Platform]
    WEATHER --> DATA
    IRR --> DATA
    RAG --> KB[Knowledge Base / pgvector]

    SENS[Virtual or Physical Sensors] --> MQTT[MQTT Broker]
    WEATHERAPI[Weather API] --> DATA
    IMG[Crop / Drone / Satellite Images] --> OBJ[Object Storage]
    MQTT --> ING[Telemetry Ingestion]
    ING --> DATA

    IRR --> PROP[Action Proposal]
    PROP --> VALID[Deterministic Validation Engine]
    VALID --> POLICY[Safety and Policy Gateway]
    POLICY --> APPROVAL[Human Approval Workflow]
    APPROVAL --> EXEC[Authorized Action Executor]
    EXEC --> SIM[Virtual Pump / Valve]
    SIM --> VERIFY[Execution Verification]
    VERIFY --> AUDIT[Audit Log and Monitoring]
    AUDIT --> UI
```

### Architecture layers

1.  **Experience layer:** Farmer, agronomist and operator dashboard.
2.  **API layer:** FastAPI endpoints, authentication and request
    validation.
3.  **Agent orchestration layer:** Supervisor and specialist agents.
4.  **Agricultural intelligence layer:** Rules, ML inference, forecasts
    and agronomy RAG.
5.  **Data layer:** Farm metadata, telemetry, spatial data, images and
    vector knowledge.
6.  **Integration layer:** MQTT, weather APIs, device adapters, drone
    and machinery interfaces.
7.  **Governance layer:** Validation, approval, policy enforcement,
    audit and emergency stop.
8.  **Execution layer:** Simulated equipment first; physical equipment
    only after controlled validation.

## 4. Agent catalogue

  -----------------------------------------------------------------------
  Agent                   Responsibilities        Example tools / inputs
  ----------------------- ----------------------- -----------------------
  Farm Supervisor         Understand the request, `get_farm_profile`,
                          delegate tasks, combine `get_plot_status`,
                          evidence and prepare a  `delegate_agent`
                          farm report             

  Soil Intelligence       Interpret soil          `get_soil_readings`,
                          moisture, temperature,  `get_soil_history`,
                          pH, EC, NPK and sensor  `detect_soil_anomaly`
                          quality                 

  Weather Intelligence    Interpret current       Weather API, forecast
                          weather, forecasts,     and alert tools
                          rainfall, humidity and  
                          wind                    

  Crop Health             Identify possible       Image inference, crop
                          disease, nutrient       observations, NDVI time
                          stress or other visual  series
                          symptoms                

  Irrigation Planning     Estimate irrigation     Soil readings, crop
                          need using crop, soil,  stage, water balance
                          weather and water       and irrigation rules
                          availability            

  Nutrient Advisory       Prepare nutrient        Soil test, crop
                          decision support from   profile, approved
                          soil tests and crop     nutrient rules
                          stage                   

  Pest Monitoring         Combine trap            Pest observations,
                          observations, field     image classifier,
                          scouting and image      weather
                          evidence                

  Drone Mission           Plan inspection         GIS boundaries,
                          missions and process    battery, weather,
                          captured imagery        mission simulator

  Machinery Maintenance   Identify abnormal       Vibration, current,
                          pump/motor behaviour    temperature, pressure,
                                                  flow

  Harvest Planning        Estimate maturity and   Crop observations,
                          coordinate labour and   yield estimates,
                          machinery               weather

  Agronomy RAG            Retrieve trusted crop   ICAR/FAO/extension
                          and agronomy references documents, pgvector
                          with citations          

  Farm Finance            Track input use,        Farm ledger and
                          labour, water and       resource usage
                          operating costs         
  -----------------------------------------------------------------------

Build the first three agents---Soil, Weather and Irrigation
Planning---before adding the rest.

## 5. Autonomy levels

  -----------------------------------------------------------------------
  Level             Capability        Example           Control
  ----------------- ----------------- ----------------- -----------------
  0                 Read-only         Read soil and     No physical
                                      weather status    action

  1                 Recommendation    Suggest           Farmer reviews
                                      irrigation or     recommendation
                                      field inspection  

  2                 Controlled,       Activate a        Policy checks and
                    low-risk action   simulated valve   explicit
                                      or schedule a     authorization
                                      simulated         
                                      inspection        

  3                 Safety-critical   Chemical          Qualified
                    operation         spraying, dosing  operator,
                                      or autonomous     agronomy review,
                                      machinery         regulatory
                                                        compliance and
                                                        equipment
                                                        interlocks
  -----------------------------------------------------------------------

Do not allow an LLM to directly control pumps, valves, sprayers, drones
or robots. The agent should create a structured proposal. A
deterministic controller and safety gateway must validate it before any
authorized executor can act.

## 6. Approval and safety workflow

``` mermaid
flowchart TD
    A[Agent prepares action proposal] --> B[Check identity and permissions]
    B --> C[Check sensor freshness and data quality]
    C --> D[Check water, equipment and operating limits]
    D --> E{Validation passed?}
    E -- No --> X[Reject or request more information]
    E -- Yes --> F[Create approval request]
    F --> G{Authorized person approves?}
    G -- No --> H[Reject / expire / cancel]
    G -- Yes --> I[Revalidate exact approved parameters]
    I --> J[Execute through deterministic controller]
    J --> K[Verify actual device state and telemetry]
    K --> L[Write audit record and report outcome]
```

### Required safety controls

-   Least-privilege access for agents, users and devices.
-   Freshness checks for sensor data; stale or missing data must block
    relevant actions.
-   Plausibility checks and sensor fault detection.
-   Hard limits enforced outside the LLM.
-   Approval bound to the exact action, plot, duration, parameters and
    expiry.
-   If the proposal changes, the old approval becomes invalid.
-   Expiring approvals and idempotency keys to prevent duplicate
    execution.
-   Manual override and emergency stop.
-   Device-side interlocks and safe default states.
-   Execution verification using independent telemetry where possible.
-   Immutable or tamper-evident audit records.
-   Human review for uncertain crop diagnoses and agronomic
    recommendations.
-   Qualified operator and regulatory checks for spraying, dosing,
    drones and machinery.

### Example approval state machine

`PROPOSED → VALIDATING → PENDING_APPROVAL → APPROVED → EXECUTING → EXECUTED`

Alternative terminal or exception states: `REJECTED`, `FAILED`,
`EXPIRED`, `CANCELLED`.

### Example approval table

``` sql
CREATE TABLE action_approvals (
    approval_id UUID PRIMARY KEY,
    farm_id VARCHAR(50) NOT NULL,
    plot_id VARCHAR(50),
    agent_name VARCHAR(100) NOT NULL,
    action_type VARCHAR(100) NOT NULL,
    proposed_action JSONB NOT NULL,
    validation_result JSONB,
    status VARCHAR(30) NOT NULL,
    requested_by VARCHAR(100),
    approved_by VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    approved_at TIMESTAMPTZ,
    executed_at TIMESTAMPTZ
);
```

Production systems should also record proposal version/hash, policy
version, approval scope, rejection reason, idempotency key, device
command ID and verification result.

## 7. Data architecture

### Core entities

-   `farms`
-   `plots`
-   `crop_profiles`
-   `soil_tests`
-   `devices`
-   `telemetry`
-   `weather_observations`
-   `crop_observations`
-   `drone_missions`
-   `irrigation_events`
-   `equipment`
-   `agent_runs`
-   `action_proposals`
-   `action_approvals`
-   `audit_logs`

### Storage choices

  -----------------------------------------------------------------------
  Data                                Suggested storage
  ----------------------------------- -----------------------------------
  Farm, user, plot and crop metadata  PostgreSQL

  Geographic boundaries and spatial   PostGIS
  queries                             

  Time-series sensor observations     TimescaleDB extension or a
                                      time-series store

  Agronomy documents and embeddings   pgvector

  Images, videos and large files      Object storage

  Cache and short-lived coordination  Redis when needed
  state                               

  Event transport                     MQTT initially; Kafka only if scale
                                      and event requirements justify it
  -----------------------------------------------------------------------

For the first prototype, plain PostgreSQL tables are sufficient. Add
TimescaleDB, PostGIS and other extensions when the project needs their
specific capabilities.

## 8. Suggested technology stack

  -----------------------------------------------------------------------
  Area                    Initial choice          Later options
  ----------------------- ----------------------- -----------------------
  Language                Python                  Python

  API                     FastAPI                 API gateway / service
                                                  decomposition

  Agent framework         Google ADK              LangGraph for durable,
                                                  explicit workflows

  LLM                     Gemini API or           OpenAI, Anthropic,
                          accessible hosted model open-source models

  Agent tools             Typed Python functions; MCP servers and service
                          MCP where useful        integrations

  Database                PostgreSQL              PostgreSQL + PostGIS +
                                                  TimescaleDB

  Vector search           pgvector                Dedicated vector DB if
                                                  justified

  IoT messaging           Mosquitto MQTT          Managed IoT platform

  Sensor simulation       Python / Wokwi          ESP32 and real sensors

  Dashboard               Grafana                 React-based farmer
                                                  dashboard

  ML / vision             PyTorch, OpenCV         YOLO and model-serving
                                                  stack

  GIS / satellite         QGIS, Sentinel-2,       PostGIS and raster
                          Google Earth Engine     pipelines

  Drone simulation        PX4 SITL, Gazebo,       Controlled field
                          QGroundControl, MAVLink testing

  Robotics                ROS 2, Gazebo, Nav2     Hardware robot platform

  Observability           LangWatch, logs,        OpenTelemetry,
                          Grafana                 Prometheus, ELK

  Deployment              Docker Compose          Cloud Run, Kubernetes
                                                  when justified

  CI/CD                   GitHub Actions or       Enterprise CI/CD and
                          equivalent              policy gates
  -----------------------------------------------------------------------

Do not introduce Kubernetes, Kafka or multiple agent frameworks on day
one. First make one end-to-end workflow reliable.

## 9. Practical assignments

### Level 1 --- Foundations

#### AG-A01: Agricultural Knowledge Assistant

**Goal:** Build a grounded RAG assistant for one crop.

Tasks: 1. Collect a small set of legally usable, trustworthy crop
documents. 2. Extract PDF text and metadata. 3. Chunk documents with
source and page metadata. 4. Generate embeddings and store them in
pgvector. 5. Implement retrieval and answer generation. 6. Return source
citations and abstain when evidence is insufficient. 7. Evaluate
retrieval and answer faithfulness on a small question set.

Deliverables: ingestion pipeline, database schema, API, sample
questions, evaluation report.

#### AG-A02: Soil Monitoring Agent

**Goal:** Ingest simulated sensor readings and identify anomalies.

Tasks: 1. Simulate moisture, temperature, pH and EC sensors. 2. Publish
readings over MQTT. 3. Ingest messages into FastAPI/PostgreSQL. 4.
Detect offline, stuck, implausible and noisy sensors. 5. Display recent
readings and alerts in Grafana.

Deliverables: sensor simulator, MQTT topics, ingestion service, anomaly
tests and dashboard.

#### AG-A03: Weather Intelligence Agent

**Goal:** Combine weather API data with farm context.

Tasks: 1. Integrate a weather API. 2. Store current and historical
observations. 3. Summarize rainfall, temperature, humidity and wind. 4.
Generate weather alerts. 5. Expose a typed tool to the supervisor agent.

Deliverables: weather client, API, agent tool and test fixtures.

#### AG-A04: Crop Advisory API

**Goal:** Provide evidence-backed crop guidance.

Tasks: 1. Create farm, plot and crop profile schemas. 2. Connect crop
profile to the RAG assistant. 3. Add crop-stage-aware prompts and rules.
4. Return evidence, confidence and limitations. 5. Add tests for
unsupported questions.

### Level 2 --- Multi-agent intelligence

#### AG-A05: Multi-Agent Irrigation Planner

**Goal:** Recommend irrigation using soil, weather and crop information.

Agents: Supervisor, Soil, Weather and Irrigation Planning.

Tasks: 1. Define typed agent inputs and outputs. 2. Retrieve plot, crop
and sensor context. 3. Apply a validated water-balance or agronomy rule.
4. Create a structured irrigation proposal. 5. Run deterministic safety
validation. 6. Request approval. 7. Execute only against a virtual
pump/valve. 8. Verify simulated flow and write an audit record.

#### AG-A06: Crop Disease Investigation

**Goal:** Identify possible crop-health issues from images.

Tasks: 1. Select an appropriately licensed dataset. 2. Build a baseline
image classifier. 3. Evaluate precision, recall, F1 and class-level
errors. 4. Add image-quality checks and uncertainty handling. 5. Combine
visual evidence with crop stage and weather context. 6. Escalate
uncertain or high-impact cases to an agronomist.

Important: a model prediction is not a definitive diagnosis. Validate on
locally relevant field images.

#### AG-A07: Fertilizer Decision Support

**Goal:** Create a nutrient advisory from soil tests and crop stage.

Tasks: 1. Model soil-test data and units. 2. Encode validated, crop- and
region-appropriate agronomy rules. 3. Generate a proposed nutrient plan
with traceable evidence. 4. Check units, constraints and missing data.
5. Require agronomist approval before any real-world application.

Never let an LLM invent fertilizer quantities or chemical dosing.

#### AG-A08: Pest Monitoring

**Goal:** Combine field scouting, trap counts and image evidence.

Tasks: 1. Create a pest observation schema. 2. Ingest manual and
simulated trap observations. 3. Add an image model where a suitable
dataset exists. 4. Correlate observations with crop stage and weather.
5. Generate inspection recommendations and escalation alerts.

### Level 3 --- Edge, drone and robotics

#### AG-A09: Drone Mission Planning

**Goal:** Plan and simulate crop-inspection missions.

Tools: PX4 SITL, Gazebo, QGroundControl, MAVLink and GIS.

Tasks: 1. Import a sample plot boundary. 2. Create a simulated
inspection route. 3. Check geofence, weather, battery and mission
constraints. 4. Simulate take-off, route and landing. 5. Process sample
imagery and generate a mission report. 6. Require an authorized operator
for real missions and comply with applicable aviation rules.

#### AG-A10: Agricultural Robot Simulation

**Goal:** Simulate a robot that navigates a plot and maps possible
weeds.

Tools: ROS 2, Gazebo, Nav2, OpenCV and simulated LiDAR/camera.

Tasks: 1. Create a simulated field environment. 2. Configure robot
sensors and localization. 3. Build a navigation route. 4. Detect
candidate weeds in sample images. 5. Stop or request review when
crop/weed classification is uncertain. 6. Log route, detections and
failures.

#### AG-A11: Predictive Machinery Maintenance

**Goal:** Detect possible pump or motor faults.

Tasks: 1. Simulate vibration, current, temperature, pressure and flow.
2. Create normal and fault scenarios. 3. Train a baseline anomaly model.
4. Evaluate false alarms and missed faults. 5. Generate maintenance
recommendations, not autonomous repair actions.

#### AG-A12: Crop Yield and Harvest Planning

**Goal:** Estimate yield and support harvest planning.

Tasks: 1. Gather historical crop, weather, soil and yield data. 2. Build
a baseline statistical/ML model. 3. Use time-aware validation and
prevent data leakage. 4. Report prediction intervals and uncertainty. 5.
Combine estimates with labour, machinery and weather availability.

### Level 4 --- Enterprise platform

#### AG-A13: Farm Digital Twin

Model plots, crops, soil zones, water tanks, pumps, valves, sensors and
equipment. Synchronize simulated/live state and support what-if
scenarios.

#### AG-A14: Multi-Farm Enterprise Platform

Design for multiple farms, plots and devices. Add tenant isolation,
RBAC, device identity, audit, API limits, monitoring and data retention.

#### AG-A15: Autonomous Agriculture Operations Centre

Coordinate specialist agents, produce daily plans, track incidents,
manage approvals, monitor execution and provide a complete operational
audit trail.

## 10. First implementation sprint: AG-S01

**Sprint objective:** Build a working soil-and-irrigation intelligence
prototype with simulated equipment.

### Day-by-day plan

  -----------------------------------------------------------------------
  Day                     Work                    Expected output
  ----------------------- ----------------------- -----------------------
  1                       Define farm, plot,      Data model and sample
                          crop, device and sensor seed data
                          models                  

  2                       Build virtual sensors   Sensor simulator
                          for 3 plots and 10      
                          devices                 

  3                       Add MQTT, FastAPI and   End-to-end telemetry
                          PostgreSQL ingestion    pipeline

  4                       Implement Soil and      Two working specialist
                          Weather agents          agents

  5                       Implement Irrigation    Multi-agent
                          Planning agent and      recommendation
                          Supervisor              

  6                       Add deterministic       Safe simulated action
                          validation and approval flow
                          workflow                

  7                       Test normal and failure Demo, test report and
                          scenarios; document     README
                          system                  
  -----------------------------------------------------------------------

### Sprint acceptance criteria

-   Three plots and ten virtual sensors can be simulated.
-   Telemetry is received and stored.
-   Sensor offline/stale/invalid cases are detected.
-   Soil and weather agents return structured results.
-   Irrigation agent produces a proposal with evidence and reason.
-   Invalid or stale data blocks the proposal.
-   Approval is required before simulated actuation.
-   Rejected, expired and duplicate requests do not actuate equipment.
-   Successful simulated actuation is verified and audited.
-   README explains setup, architecture, API and tests.

## 11. Suggested repository structure

``` text
agrimind-ai/
├── README.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── docs/
│   ├── architecture.md
│   ├── safety-and-approval.md
│   ├── data-model.md
│   ├── adr/
│   └── diagrams/
├── config/
│   ├── agents.yaml
│   └── farm_rules.yaml
├── data/
│   ├── sample/
│   └── knowledge_base/
├── simulator/
│   ├── sensors/
│   ├── weather/
│   └── equipment/
├── src/
│   └── agrimind/
│       ├── api/
│       ├── agents/
│       │   ├── supervisor/
│       │   ├── soil/
│       │   ├── weather/
│       │   └── irrigation/
│       ├── tools/
│       ├── workflows/
│       ├── safety/
│       ├── services/
│       ├── models/
│       ├── repositories/
│       └── observability/
├── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── scenarios/
│   └── evaluation/
└── scripts/
```

## 12. Example agent contracts

Use structured, typed tool inputs and outputs. Keep read operations
separate from action proposals.

### Soil query example

``` python
from typing import Literal
from pydantic import BaseModel

class SoilQuery(BaseModel):
    farm_id: str
    plot_id: str
    parameter: Literal["moisture", "temperature", "ph", "ec"]

def get_soil_status(query: SoilQuery) -> dict:
    # Replace this stub with a repository/database lookup.
    return {
        "farm_id": query.farm_id,
        "plot_id": query.plot_id,
        "parameter": query.parameter,
        "value": 32.5,
        "unit": "%",
        "observed_at": "2026-12-18T10:00:00Z",
        "quality": "SIMULATED"
    }
```

### Irrigation proposal example

``` python
from pydantic import BaseModel, Field

class IrrigationProposal(BaseModel):
    farm_id: str
    plot_id: str
    duration_minutes: int = Field(ge=1, le=60)
    reason: str
    evidence_ids: list[str]

def create_irrigation_proposal(proposal: IrrigationProposal) -> dict:
    # This function records a proposal only. It does not operate equipment.
    return {
        "status": "PENDING_VALIDATION",
        "action_type": "IRRIGATION",
        "proposal": proposal.model_dump()
    }
```

### Suggested structured agent response

``` json
{
  "agent": "irrigation_planning",
  "farm_id": "farm-001",
  "plot_id": "plot-001",
  "assessment": "Soil moisture is below the configured prototype threshold.",
  "evidence": [
    "soil-reading-123",
    "weather-forecast-456",
    "crop-profile-001"
  ],
  "confidence": 0.82,
  "recommendation": {
    "action": "PROPOSE_IRRIGATION",
    "duration_minutes": 12
  },
  "requires_validation": true,
  "requires_approval": true
}
```

The example duration is placeholder data for testing only. Real
irrigation duration must come from validated crop, soil, flow-rate and
local agronomy calculations.

## 13. Evaluation and testing strategy

### Technical metrics

-   API availability and latency.
-   MQTT message delivery and ingestion delay.
-   Sensor freshness and missing-data rate.
-   Tool-call success and schema validity.
-   Agent task completion rate.
-   RAG retrieval precision/recall and answer faithfulness.
-   Model precision, recall, F1 and calibration.
-   Workflow completion and recovery rate.
-   Duplicate command prevention.
-   Approval-policy compliance.
-   Execution verification success.
-   Cost per agent run.

### Agriculture and operational metrics

-   Irrigation recommendation agreement with qualified agronomists.
-   Water consumed per plot and per crop cycle.
-   Crop-health alert usefulness.
-   False alarm and missed issue rates.
-   Input usage and operating cost.
-   Yield prediction error.
-   Time from alert to field inspection.
-   Farmer/operator acceptance.

### Initial scenario test set

Create at least 100 scenarios:

  Scenario group                  Count
  --------------------------- ---------
  Normal irrigation cases            20
  Faulty or stale sensors            20
  Weather constraints                15
  Crop-health observations           15
  Water shortage                     10
  Approval rejected/expired          10
  Equipment failure                  10
  **Total**                     **100**

Test both agricultural correctness and software execution correctness.
Passing an API test does not prove that a farming recommendation is
agronomically sound.

## 14. Six-month learning and delivery roadmap

Assumption: approximately 1.5--2 hours of focused work per day. Adjust
the pace to fit work and personal commitments.

  -----------------------------------------------------------------------
  Month                   Focus                   Main outcomes
  ----------------------- ----------------------- -----------------------
  1                       Python services, farm   AG-A01 to AG-A03
                          data, ADK, RAG, sensors 
                          and weather             

  2                       Multi-agent workflows,  AG-A04 to AG-A05
                          MQTT, irrigation,       
                          approval and safety     

  3                       PyTorch, OpenCV, crop   AG-A06 to AG-A08
                          health, pest monitoring 
                          and GIS                 

  4                       Drone simulation and    AG-A09 to AG-A10
                          robotics fundamentals   

  5                       Predictive maintenance, AG-A11 to AG-A13
                          yield planning, digital 
                          twin and observability  

  6                       Multi-tenancy, cloud    AG-A14 to AG-A15
                          deployment, security    
                          and operations centre   
  -----------------------------------------------------------------------

### Learning topics alongside implementation

-   **Agronomy:** soil properties, crop growth stages,
    evapotranspiration, irrigation scheduling, nutrient management,
    integrated pest management and local crop practices.
-   **IoT:** sensor calibration, MQTT, device identity, edge
    connectivity, power and connectivity constraints.
-   **AI/ML:** classification, anomaly detection, time-series
    forecasting, computer vision, uncertainty and model evaluation.
-   **Agentic AI:** tool design, state, orchestration, retries,
    approvals, memory boundaries and observability.
-   **GIS/remote sensing:** coordinate systems, raster/vector data,
    Sentinel-2, vegetation indices and cloud masking.
-   **Robotics:** PX4, MAVLink, ROS 2, navigation, geofencing and
    simulation.
-   **Cloud/platform:** containers, CI/CD, secrets, IAM, monitoring,
    backup and disaster recovery.

## 15. Agricultural knowledge and validation

Technology alone is not enough. Each crop and region has different soil,
climate, water, pest and management requirements.

For every supported crop, document:

-   Crop variety and growth stages.
-   Soil type and soil-test interpretation.
-   Local climate and seasonal calendar.
-   Water source, irrigation method and flow capacity.
-   Locally validated irrigation practices.
-   Nutrient requirements and locally approved recommendations.
-   Common pests and diseases.
-   Harvest indicators and expected yield ranges.
-   Relevant local regulations and safety practices.

Use trusted, current sources such as national and state agricultural
research institutions, agricultural universities, extension services and
relevant FAO materials. Have local agronomists review rules and
recommendations before field use. Do not treat an internet document or
LLM response as a substitute for local expert validation.

## 16. Deployment strategy

### Stage 1: Local development

-   Python virtual environment.
-   FastAPI.
-   PostgreSQL.
-   Mosquitto MQTT.
-   Google ADK.
-   Simulated sensor and equipment services.
-   Grafana.
-   Docker Compose where practical.

### Stage 2: Cloud prototype

-   Containerize backend and workers.
-   Deploy API and agent services to a suitable managed container
    platform.
-   Use managed PostgreSQL and object storage.
-   Configure secret management and IAM.
-   Add monitoring, backups and CI/CD.
-   Keep device access simulated until the cloud workflow is secure.

### Stage 3: Hardware-in-the-loop

-   Connect a development board and non-hazardous sensors.
-   Validate calibration, timestamps, network loss and device identity.
-   Use a test pump/valve rig with safe limits and physical isolation.
-   Confirm emergency stop and manual override.

### Stage 4: Supervised field pilot

-   Start with read-only monitoring.
-   Compare recommendations with a qualified agronomist.
-   Run recommendations in shadow mode before allowing controlled
    actions.
-   Begin with low-risk, reversible actions.
-   Measure outcomes and record failures.
-   Obtain all required permissions and comply with applicable local
    rules.

### Stage 5: Production readiness

-   Threat modelling and security review.
-   Multi-tenant isolation and access control.
-   Disaster recovery and data retention.
-   Device lifecycle and firmware management.
-   Incident response and audit.
-   Model monitoring, drift detection and retraining governance.
-   Agronomist/operator sign-off and documented operating procedures.

## 17. Security and responsible AI

-   Authenticate users, services and devices.
-   Use role-based and least-privilege permissions.
-   Keep API keys and secrets out of source control.
-   Validate all tool inputs and outputs.
-   Treat retrieved documents, sensor payloads and external content as
    untrusted data.
-   Protect against prompt injection through retrieved content and tool
    responses.
-   Restrict agent tools to the minimum required capability.
-   Separate read-only tools from proposal and execution tools.
-   Require policy checks outside the LLM.
-   Log agent decisions, tool calls, model versions and approval events.
-   Apply data minimization, retention and access controls to farm and
    personal data.
-   Test adversarial, malformed, stale and conflicting inputs.
-   Provide a clear human override and incident process.

## 18. Key design decisions

1.  Start with one orchestrator framework. Use Google ADK for the first
    build; evaluate LangGraph later if durable stateful workflows
    require it.
2.  Start with three agents, not twelve.
3.  Use PostgreSQL first; add specialized extensions when justified.
4.  Simulate sensors and equipment before connecting hardware.
5.  Keep agronomy calculations in validated code/rules or reviewed
    models.
6.  Keep physical execution behind a deterministic safety gateway.
7.  Use a human approval workflow for consequential actions.
8.  Measure agricultural outcomes, not just LLM response quality.
9.  Add drones and robots only after the data, safety and simulation
    foundations are working.
10. Keep every project assignment independently testable and
    demonstrable.

## 19. Definition of success

The first successful milestone is not a fully autonomous farm. It is a
reliable prototype that can:

-   Ingest simulated soil and weather data.
-   Detect bad or stale readings.
-   Explain the current state of a plot using evidence.
-   Produce a traceable irrigation proposal.
-   Block unsafe or unsupported proposals.
-   Obtain and record human approval.
-   Operate only simulated equipment.
-   Verify the simulated result.
-   Produce an auditable report.

After that milestone is stable, expand to crop-health intelligence,
nutrient decision support, GIS, drones, robotics and the digital twin.

------------------------------------------------------------------------

## Appendix A --- Suggested first sprint backlog

  -----------------------------------------------------------------------
  ID                User story        Priority          Acceptance
                                                        evidence
  ----------------- ----------------- ----------------- -----------------
  S01-01            As a developer, I High              Seed data and API
                    can create farms                    test
                    and plots                           

  S01-02            As a developer, I High              Repeatable
                    can simulate soil                   simulator
                    sensors                             

  S01-03            As a system, I    High              Integration test
                    can ingest MQTT                     
                    readings                            

  S01-04            As a farmer, I    High              API/dashboard
                    can view plot                       output
                    soil status                         

  S01-05            As a system, I    High              Scenario test
                    can detect stale                    
                    sensors                             

  S01-06            As a system, I    High              API test with
                    can retrieve                        fixture
                    weather context                     

  S01-07            As a farmer, I    High              Structured agent
                    can receive an                      output
                    irrigation                          
                    proposal                            

  S01-08            As a system, I    High              Policy test cases
                    can validate a                      
                    proposal                            

  S01-09            As an authorized  High              Approval workflow
                    user, I can                         test
                    approve/reject                      

  S01-10            As a system, I    High              Audit and
                    can simulate and                    verification
                    verify actuation                    record
  -----------------------------------------------------------------------

## Appendix B --- Glossary

-   **Agent:** A software component that reasons over a bounded task and
    uses approved tools.
-   **Agent orchestration:** Coordination of agents, tools and workflow
    state.
-   **Digital twin:** A software representation of a physical farm or
    asset, updated with observations and used for simulation.
-   **NDVI:** Normalized Difference Vegetation Index, a remote-sensing
    indicator of vegetation greenness; not a definitive disease
    diagnosis.
-   **MQTT:** Lightweight publish/subscribe messaging protocol commonly
    used in IoT.
-   **MCP:** Model Context Protocol, a standard way to expose tools and
    context to compatible AI clients.
-   **RAG:** Retrieval-Augmented Generation, where relevant source
    material is retrieved to ground model responses.
-   **SITL:** Software-in-the-loop simulation, where flight software
    runs against a simulated environment.
-   **Hardware-in-the-loop:** Testing real hardware components with a
    simulated system.
-   **RBAC:** Role-Based Access Control.
-   **Idempotency:** A property that makes repeated requests safe from
    causing duplicate effects.

------------------------------------------------------------------------

**Project principle:** Build an evidence-based agricultural
decision-support system first. Earn autonomy through measured
reliability, expert validation and safety controls---not by giving an
LLM unrestricted control of farm equipment.
