# Design Document: AI-Powered Healthcare Platform for India

## Overview

The AI-Powered Healthcare Platform is a distributed system combining edge computing with cloud-based AI services to digitize India's healthcare ecosystem. The architecture follows a layered approach with smart hardware devices at the edge, AWS cloud services for scalable backend processing, and AI models for handwriting recognition and analytics.

The system addresses the unique challenges of Indian healthcare: intermittent connectivity in rural areas, diverse handwriting styles across languages, and the need for real-time prescription processing. By implementing offline-first edge devices with intelligent cloud synchronization, the platform ensures continuous operation while maintaining data consistency and enabling advanced analytics.

Key architectural principles:
- **Offline-first design**: Smart devices operate independently with local storage and sync when connected
- **Event-driven architecture**: Asynchronous processing for OCR, analytics, and notifications
- **Microservices pattern**: Independent services for prescriptions, pharmacy, labs, and analytics
- **AI-powered automation**: Machine learning for handwriting recognition with continuous improvement
- **Security by design**: End-to-end encryption, role-based access, and audit logging

## Architecture

### High-Level System Architecture

The platform consists of five primary layers:

```
┌─────────────────────────────────────────────────────────────────┐
│                    User & Device Layer                          │
│  [Doctors] [Pharmacists] [Lab Techs] [Smart Devices]          │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│                      Edge Layer                                 │
│  [Local Storage] [Sync Manager] [Device Controller]           │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS/MQTT
┌────────────────────────▼────────────────────────────────────────┐
│                   Cloud SaaS Layer (AWS)                        │
│  [API Gateway] [Auth Service] [Prescription Service]           │
│  [Pharmacy Service] [Lab Service] [Patient Service]            │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│                  AI Processing Layer                            │
│  [OCR Engine] [Reinforcement Learning] [Prediction Models]     │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────┐
│                 Analytics Dashboard Layer                       │
│  [Disease Trends] [Medicine Demand] [Regional Insights]        │
└─────────────────────────────────────────────────────────────────┘
```

### Layer Responsibilities

**User & Device Layer**:
- Healthcare providers interact through web interfaces and smart devices
- Smart devices handle printing, scanning, and barcode reading
- Provides immediate feedback for prescription creation and scanning

**Edge Layer**:
- Maintains local SQLite database for offline operation
- Queues transactions for cloud synchronization
- Manages device hardware (printer, scanner, barcode reader)
- Implements conflict resolution for offline edits

**Cloud SaaS Layer**:
- RESTful APIs for all healthcare operations
- Stateless microservices for horizontal scaling
- Centralized authentication and authorization
- Real-time data synchronization with edge devices

**AI Processing Layer**:
- Asynchronous OCR processing for handwritten prescriptions
- Continuous model training from correction feedback
- Batch analytics processing for disease trends
- Demand forecasting using time-series models

**Analytics Dashboard Layer**:
- Real-time visualization of health metrics
- Aggregated reporting for government and pharma analysts
- Anonymized data views for privacy compliance
- Export capabilities for external analysis


## Components and Interfaces

### Smart Healthcare Device

**Purpose**: Edge computing device integrating printer, scanner, and barcode reader for offline-capable healthcare workflows.

**Hardware Components**:
- Thermal printer (80mm width) for prescription printing
- Flatbed scanner (300+ DPI) for document digitization
- 1D/2D barcode scanner for Health Card and prescription scanning
- Raspberry Pi 4 (4GB RAM) for local processing
- 128GB SD card for local storage
- 7-inch touchscreen for device status and configuration

**Software Components**:
- **Device Controller**: Python service managing hardware interfaces
- **Local Database**: SQLite for offline transaction storage
- **Sync Manager**: Background service for cloud synchronization
- **Print Queue**: CUPS-based print job management
- **Scanner Service**: SANE-based document scanning

**Interfaces**:
```typescript
interface SmartDevice {
  // Health Card scanning
  scanHealthCard(): Promise<HealthCardData>
  
  // Prescription operations
  printPrescription(prescription: Prescription): Promise<PrintJob>
  scanHandwrittenPrescription(): Promise<ScannedImage>
  
  // Barcode operations
  scanBarcode(): Promise<BarcodeData>
  generateBarcode(data: string): Promise<BarcodeImage>
  
  // Sync operations
  syncWithCloud(): Promise<SyncResult>
  getOfflineTransactions(): Promise<Transaction[]>
  
  // Device status
  getDeviceStatus(): DeviceStatus
  checkConnectivity(): Promise<boolean>
}

interface HealthCardData {
  cardId: string
  scannedAt: Date
  imageData?: Buffer
}

interface ScannedImage {
  imageId: string
  imageData: Buffer
  resolution: number
  format: 'jpeg' | 'png'
  scannedAt: Date
}

interface SyncResult {
  transactionsSynced: number
  conflicts: Conflict[]
  lastSyncTime: Date
  success: boolean
}
```

### Prescription Management Service

**Purpose**: Core service handling digital and handwritten prescription creation, storage, and retrieval.

**Responsibilities**:
- Create and store prescriptions in structured format
- Generate unique prescription identifiers and barcodes
- Trigger OCR processing for handwritten prescriptions
- Manage prescription history for patients
- Handle prescription amendments and corrections

**Data Model**:
```typescript
interface Prescription {
  prescriptionId: string
  patientId: string
  doctorId: string
  facilityId: string
  createdAt: Date
  prescriptionType: 'digital' | 'handwritten'
  
  // Clinical data
  diagnosis: string
  medicines: Medicine[]
  instructions: string
  followUpDate?: Date
  
  // Metadata
  barcodeTicket: string
  status: 'draft' | 'finalized' | 'dispensed'
  
  // Handwritten specific
  scannedImageUrl?: string
  ocrProcessingStatus?: 'pending' | 'processing' | 'completed' | 'failed'
  ocrConfidenceScore?: number
}

interface Medicine {
  medicineId: string
  name: string
  genericName?: string
  dosage: string
  frequency: string
  duration: string
  quantity: number
  instructions?: string
}
```

**API Endpoints**:
```
POST   /api/v1/prescriptions              - Create new prescription
GET    /api/v1/prescriptions/:id          - Get prescription by ID
GET    /api/v1/prescriptions/barcode/:code - Get prescription by barcode
PUT    /api/v1/prescriptions/:id          - Update prescription
GET    /api/v1/patients/:id/prescriptions - Get patient prescription history
POST   /api/v1/prescriptions/:id/ocr      - Trigger OCR processing
PUT    /api/v1/prescriptions/:id/ocr      - Submit OCR corrections
```


### Pharmacy Billing Module

**Purpose**: Manage medicine dispensing, billing, and inventory tracking for pharmacies.

**Responsibilities**:
- Retrieve prescriptions via barcode scanning
- Map generic medicines to available brands
- Calculate billing amounts based on medicine prices
- Track medicine inventory and shortages
- Generate dispensing receipts

**Data Model**:
```typescript
interface PharmacyTransaction {
  transactionId: string
  prescriptionId: string
  pharmacyId: string
  pharmacistId: string
  transactionDate: Date
  
  dispensedMedicines: DispensedMedicine[]
  totalAmount: number
  paymentMethod: 'cash' | 'card' | 'upi' | 'insurance'
  paymentStatus: 'pending' | 'completed' | 'failed'
  
  receiptNumber: string
}

interface DispensedMedicine {
  prescribedMedicineId: string
  dispensedMedicineId: string
  brandName: string
  genericName: string
  quantity: number
  unitPrice: number
  totalPrice: number
  batchNumber: string
  expiryDate: Date
  status: 'dispensed' | 'unavailable' | 'substituted'
}

interface MedicineInventory {
  medicineId: string
  pharmacyId: string
  brandName: string
  genericName: string
  composition: string
  currentStock: number
  reorderLevel: number
  unitPrice: number
  lastRestocked: Date
}
```

**API Endpoints**:
```
GET    /api/v1/pharmacy/prescriptions/:barcode - Get prescription for dispensing
POST   /api/v1/pharmacy/transactions           - Create pharmacy transaction
PUT    /api/v1/pharmacy/transactions/:id       - Update transaction
GET    /api/v1/pharmacy/inventory              - Get pharmacy inventory
PUT    /api/v1/pharmacy/inventory/:id          - Update inventory item
GET    /api/v1/pharmacy/medicines/search       - Search medicines by name/composition
GET    /api/v1/pharmacy/medicines/:id/alternatives - Get brand alternatives
```

### Lab Report Module

**Purpose**: Manage diagnostic test requests, sample tracking, and report uploads.

**Responsibilities**:
- Create lab test requests from doctor prescriptions
- Generate unique barcodes for sample tracking
- Upload and store lab reports
- Notify doctors when reports are available
- Associate reports with patient records

**Data Model**:
```typescript
interface LabRequest {
  requestId: string
  patientId: string
  doctorId: string
  facilityId: string
  requestDate: Date
  
  tests: LabTest[]
  priority: 'routine' | 'urgent' | 'stat'
  clinicalNotes?: string
  
  barcodeTicket: string
  status: 'pending' | 'sample_collected' | 'in_progress' | 'completed'
}

interface LabTest {
  testId: string
  testName: string
  testCode: string
  category: string
  sampleType: 'blood' | 'urine' | 'stool' | 'other'
  instructions?: string
}

interface LabReport {
  reportId: string
  requestId: string
  labId: string
  technicianId: string
  completedDate: Date
  
  results: TestResult[]
  reportFileUrl: string
  reportFormat: 'pdf' | 'image'
  
  verifiedBy?: string
  verifiedDate?: Date
  status: 'draft' | 'verified' | 'delivered'
}

interface TestResult {
  testId: string
  testName: string
  value: string
  unit: string
  referenceRange: string
  abnormalFlag?: 'high' | 'low' | 'critical'
  notes?: string
}
```

**API Endpoints**:
```
POST   /api/v1/lab/requests                - Create lab request
GET    /api/v1/lab/requests/:id            - Get lab request
GET    /api/v1/lab/requests/barcode/:code  - Get request by barcode
POST   /api/v1/lab/reports                 - Upload lab report
GET    /api/v1/lab/reports/:id             - Get lab report
GET    /api/v1/patients/:id/lab-reports    - Get patient lab history
PUT    /api/v1/lab/reports/:id/verify      - Verify lab report
```


### Health Card Identity Service

**Purpose**: Manage patient identity through Health Card system and maintain patient records.

**Responsibilities**:
- Register new patients with Health Card IDs
- Retrieve patient records via Health Card scanning
- Maintain patient demographics and medical history
- Handle patient data updates and corrections
- Ensure patient data privacy and consent management

**Data Model**:
```typescript
interface Patient {
  patientId: string
  healthCardId: string
  
  // Demographics
  firstName: string
  lastName: string
  dateOfBirth: Date
  gender: 'male' | 'female' | 'other'
  bloodGroup?: string
  
  // Contact
  phoneNumber: string
  email?: string
  address: Address
  
  // Medical
  allergies: string[]
  chronicConditions: string[]
  emergencyContact: EmergencyContact
  
  // Metadata
  registeredAt: Date
  registeredBy: string
  lastUpdated: Date
  consentGiven: boolean
}

interface Address {
  line1: string
  line2?: string
  city: string
  state: string
  pincode: string
  country: string
}

interface EmergencyContact {
  name: string
  relationship: string
  phoneNumber: string
}
```

**API Endpoints**:
```
POST   /api/v1/patients                    - Register new patient
GET    /api/v1/patients/:id                - Get patient by ID
GET    /api/v1/patients/healthcard/:cardId - Get patient by Health Card
PUT    /api/v1/patients/:id                - Update patient information
GET    /api/v1/patients/:id/history        - Get complete medical history
POST   /api/v1/patients/:id/consent        - Update consent preferences
```

### Authentication and Authorization Service

**Purpose**: Manage user authentication, session management, and role-based access control.

**Responsibilities**:
- Authenticate users with secure password hashing
- Issue and validate JWT tokens for API access
- Enforce role-based permissions
- Manage user accounts and roles
- Log authentication events for security auditing

**Data Model**:
```typescript
interface User {
  userId: string
  username: string
  passwordHash: string
  
  role: UserRole
  facilityId: string
  
  firstName: string
  lastName: string
  email: string
  phoneNumber: string
  
  isActive: boolean
  createdAt: Date
  lastLogin?: Date
}

enum UserRole {
  DOCTOR = 'doctor',
  PHARMACIST = 'pharmacist',
  LAB_TECHNICIAN = 'lab_technician',
  HOSPITAL_ADMIN = 'hospital_admin',
  GOVERNMENT_ANALYST = 'government_analyst',
  PHARMA_ANALYST = 'pharma_analyst'
}

interface Permission {
  resource: string
  actions: ('create' | 'read' | 'update' | 'delete')[]
}

// Role-based permissions matrix
const ROLE_PERMISSIONS: Record<UserRole, Permission[]> = {
  [UserRole.DOCTOR]: [
    { resource: 'prescriptions', actions: ['create', 'read', 'update'] },
    { resource: 'patients', actions: ['create', 'read', 'update'] },
    { resource: 'lab_requests', actions: ['create', 'read'] },
    { resource: 'lab_reports', actions: ['read'] }
  ],
  [UserRole.PHARMACIST]: [
    { resource: 'prescriptions', actions: ['read'] },
    { resource: 'pharmacy_transactions', actions: ['create', 'read'] },
    { resource: 'inventory', actions: ['read', 'update'] }
  ],
  [UserRole.LAB_TECHNICIAN]: [
    { resource: 'lab_requests', actions: ['read'] },
    { resource: 'lab_reports', actions: ['create', 'read', 'update'] }
  ],
  [UserRole.HOSPITAL_ADMIN]: [
    { resource: 'users', actions: ['create', 'read', 'update', 'delete'] },
    { resource: 'facilities', actions: ['read', 'update'] },
    { resource: 'audit_logs', actions: ['read'] }
  ],
  [UserRole.GOVERNMENT_ANALYST]: [
    { resource: 'analytics', actions: ['read'] },
    { resource: 'disease_trends', actions: ['read'] }
  ],
  [UserRole.PHARMA_ANALYST]: [
    { resource: 'analytics', actions: ['read'] },
    { resource: 'medicine_demand', actions: ['read'] }
  ]
}
```

**API Endpoints**:
```
POST   /api/v1/auth/login                  - Authenticate user
POST   /api/v1/auth/logout                 - Invalidate session
POST   /api/v1/auth/refresh                - Refresh JWT token
GET    /api/v1/auth/me                     - Get current user info
POST   /api/v1/users                       - Create user (admin only)
GET    /api/v1/users/:id                   - Get user details
PUT    /api/v1/users/:id                   - Update user
DELETE /api/v1/users/:id                   - Deactivate user
```


## Data Models

### Core Entity Relationships

```
Patient (1) ──── (N) Prescription
Patient (1) ──── (N) LabRequest
Prescription (1) ──── (1) PharmacyTransaction
LabRequest (1) ──── (1) LabReport
User (1) ──── (N) Prescription (as doctor)
User (1) ──── (N) PharmacyTransaction (as pharmacist)
User (1) ──── (N) LabReport (as technician)
Facility (1) ──── (N) User
Facility (1) ──── (N) Prescription
```

### Database Schema Design

**Relational Database (Amazon RDS - PostgreSQL)**:

Used for transactional data requiring ACID properties and complex queries.

```sql
-- Patients table
CREATE TABLE patients (
  patient_id UUID PRIMARY KEY,
  health_card_id VARCHAR(50) UNIQUE NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE NOT NULL,
  gender VARCHAR(20),
  blood_group VARCHAR(10),
  phone_number VARCHAR(20),
  email VARCHAR(100),
  address JSONB,
  allergies TEXT[],
  chronic_conditions TEXT[],
  emergency_contact JSONB,
  registered_at TIMESTAMP DEFAULT NOW(),
  registered_by UUID REFERENCES users(user_id),
  last_updated TIMESTAMP DEFAULT NOW(),
  consent_given BOOLEAN DEFAULT FALSE,
  INDEX idx_health_card (health_card_id),
  INDEX idx_phone (phone_number)
);

-- Prescriptions table
CREATE TABLE prescriptions (
  prescription_id UUID PRIMARY KEY,
  patient_id UUID REFERENCES patients(patient_id),
  doctor_id UUID REFERENCES users(user_id),
  facility_id UUID REFERENCES facilities(facility_id),
  created_at TIMESTAMP DEFAULT NOW(),
  prescription_type VARCHAR(20) CHECK (prescription_type IN ('digital', 'handwritten')),
  diagnosis TEXT,
  medicines JSONB,
  instructions TEXT,
  follow_up_date DATE,
  barcode_ticket VARCHAR(100) UNIQUE NOT NULL,
  status VARCHAR(20) DEFAULT 'draft',
  scanned_image_url TEXT,
  ocr_processing_status VARCHAR(20),
  ocr_confidence_score DECIMAL(5,2),
  INDEX idx_patient (patient_id),
  INDEX idx_barcode (barcode_ticket),
  INDEX idx_created_at (created_at)
);

-- Users table
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL,
  facility_id UUID REFERENCES facilities(facility_id),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(100),
  phone_number VARCHAR(20),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP,
  INDEX idx_username (username),
  INDEX idx_facility (facility_id)
);

-- Pharmacy transactions table
CREATE TABLE pharmacy_transactions (
  transaction_id UUID PRIMARY KEY,
  prescription_id UUID REFERENCES prescriptions(prescription_id),
  pharmacy_id UUID REFERENCES facilities(facility_id),
  pharmacist_id UUID REFERENCES users(user_id),
  transaction_date TIMESTAMP DEFAULT NOW(),
  dispensed_medicines JSONB,
  total_amount DECIMAL(10,2),
  payment_method VARCHAR(20),
  payment_status VARCHAR(20),
  receipt_number VARCHAR(50),
  INDEX idx_prescription (prescription_id),
  INDEX idx_pharmacy (pharmacy_id),
  INDEX idx_date (transaction_date)
);

-- Lab requests table
CREATE TABLE lab_requests (
  request_id UUID PRIMARY KEY,
  patient_id UUID REFERENCES patients(patient_id),
  doctor_id UUID REFERENCES users(user_id),
  facility_id UUID REFERENCES facilities(facility_id),
  request_date TIMESTAMP DEFAULT NOW(),
  tests JSONB,
  priority VARCHAR(20),
  clinical_notes TEXT,
  barcode_ticket VARCHAR(100) UNIQUE NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  INDEX idx_patient (patient_id),
  INDEX idx_barcode (barcode_ticket),
  INDEX idx_status (status)
);

-- Lab reports table
CREATE TABLE lab_reports (
  report_id UUID PRIMARY KEY,
  request_id UUID REFERENCES lab_requests(request_id),
  lab_id UUID REFERENCES facilities(facility_id),
  technician_id UUID REFERENCES users(user_id),
  completed_date TIMESTAMP DEFAULT NOW(),
  results JSONB,
  report_file_url TEXT,
  report_format VARCHAR(10),
  verified_by UUID REFERENCES users(user_id),
  verified_date TIMESTAMP,
  status VARCHAR(20) DEFAULT 'draft',
  INDEX idx_request (request_id),
  INDEX idx_completed_date (completed_date)
);
```

**NoSQL Database (Amazon DynamoDB)**:

Used for high-throughput operations and flexible schema requirements.

```typescript
// Device sync queue table
{
  TableName: "DeviceSyncQueue",
  KeySchema: [
    { AttributeName: "deviceId", KeyType: "HASH" },
    { AttributeName: "timestamp", KeyType: "RANGE" }
  ],
  Attributes: {
    deviceId: "string",
    timestamp: "number",
    transactionType: "string",
    transactionData: "map",
    syncStatus: "string",
    retryCount: "number"
  },
  GlobalSecondaryIndexes: [
    {
      IndexName: "SyncStatusIndex",
      KeySchema: [
        { AttributeName: "syncStatus", KeyType: "HASH" },
        { AttributeName: "timestamp", KeyType: "RANGE" }
      ]
    }
  ]
}

// OCR processing queue table
{
  TableName: "OCRProcessingQueue",
  KeySchema: [
    { AttributeName: "prescriptionId", KeyType: "HASH" }
  ],
  Attributes: {
    prescriptionId: "string",
    imageUrl: "string",
    submittedAt: "number",
    processingStatus: "string",
    ocrResult: "map",
    confidenceScore: "number",
    correctionData: "map"
  }
}

// Analytics aggregation table
{
  TableName: "HealthAnalytics",
  KeySchema: [
    { AttributeName: "aggregationType", KeyType: "HASH" },
    { AttributeName: "timePeriod", KeyType: "RANGE" }
  ],
  Attributes: {
    aggregationType: "string", // "disease_trend", "medicine_demand"
    timePeriod: "string", // "2024-01-01"
    region: "string",
    metrics: "map",
    lastUpdated: "number"
  }
}
```


## Data Flow Design

### Patient-to-Pharmacy Workflow

```
1. Patient Visit
   ├─> Doctor scans Health Card
   ├─> Platform retrieves/creates Patient Entity
   └─> Doctor views patient history

2. Prescription Creation (Digital Path)
   ├─> Doctor enters diagnosis and medicines
   ├─> Platform validates prescription data
   ├─> Platform generates barcode ticket
   ├─> Smart Device prints prescription
   └─> Prescription stored in database

3. Prescription Creation (Handwritten Path)
   ├─> Doctor writes prescription on paper
   ├─> Smart Device scans handwritten prescription
   ├─> Image uploaded to S3
   ├─> OCR processing triggered (async)
   ├─> AI OCR Engine extracts text
   ├─> Doctor reviews and corrects OCR results
   ├─> Corrections fed to Reinforcement Learning
   ├─> Platform generates barcode ticket
   ├─> Smart Device prints prescription with barcode
   └─> Prescription stored in database

4. Pharmacy Dispensing
   ├─> Pharmacist scans prescription barcode
   ├─> Platform retrieves prescription details
   ├─> Pharmacy System displays medicines
   ├─> Pharmacist marks medicines as dispensed
   ├─> System maps generics to available brands
   ├─> Billing calculated and receipt generated
   ├─> Inventory updated
   └─> Transaction recorded in database

5. Analytics Processing (Async)
   ├─> Prescription data anonymized
   ├─> Disease trends aggregated by region
   ├─> Medicine demand patterns calculated
   └─> Analytics dashboard updated
```

### Lab Request Workflow

```
1. Lab Request Creation
   ├─> Doctor creates lab request for patient
   ├─> Platform generates lab barcode ticket
   ├─> Smart Device prints lab request form
   └─> Request stored in database

2. Sample Collection
   ├─> Lab Technician scans lab barcode
   ├─> Platform displays patient and test details
   ├─> Sample collected and labeled
   └─> Request status updated to "sample_collected"

3. Test Processing
   ├─> Lab performs diagnostic tests
   ├─> Results entered into Lab System
   ├─> Lab Technician uploads report PDF
   ├─> Report stored in S3
   └─> Request status updated to "completed"

4. Report Delivery
   ├─> Platform notifies requesting doctor
   ├─> Doctor accesses report from patient history
   └─> Report associated with Patient Entity
```

### Offline-to-Cloud Synchronization

```
1. Offline Operation
   ├─> Smart Device detects network loss
   ├─> All transactions stored in local SQLite
   ├─> Transactions queued with timestamps
   └─> Device continues normal operation

2. Connectivity Restored
   ├─> Sync Manager detects network availability
   ├─> Transactions sorted chronologically
   └─> Sync process initiated

3. Cloud Synchronization
   ├─> Transactions uploaded in batches
   ├─> Platform validates each transaction
   ├─> Conflict detection performed
   │   ├─> No conflict: Transaction applied
   │   └─> Conflict detected: Last-write-wins + log
   ├─> Acknowledgment sent to device
   └─> Local transactions marked as synced

4. Post-Sync Processing
   ├─> OCR processing triggered for handwritten prescriptions
   ├─> Analytics aggregations updated
   ├─> Notifications sent to relevant users
   └─> Sync status updated in device
```

### Barcode Ticket Lifecycle

```
1. Generation
   ├─> Unique ID generated (UUID)
   ├─> Barcode encoded using Code 128
   ├─> Mapping stored: barcode → resource ID
   └─> Barcode image generated

2. Printing
   ├─> Barcode embedded in prescription/lab form
   ├─> Human-readable ID printed below barcode
   └─> Document printed via Smart Device

3. Scanning
   ├─> Barcode scanned by Smart Device
   ├─> Barcode decoded to extract ID
   ├─> Platform queried with barcode ID
   └─> Associated resource retrieved

4. Validation
   ├─> Barcode format validated
   ├─> Expiry checked (if applicable)
   ├─> Resource existence verified
   └─> Access permissions checked

5. Archival
   ├─> Barcode remains valid for 5 years
   ├─> Historical lookups supported
   └─> Audit trail maintained
```


## AWS Architecture Design

### Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud (ap-south-1)                   │
│                                                                 │
│  ┌──────────────┐         ┌─────────────────┐                 │
│  │   Route 53   │────────>│  CloudFront CDN │                 │
│  └──────────────┘         └────────┬────────┘                 │
│                                     │                           │
│  ┌──────────────────────────────────▼─────────────────────┐   │
│  │              API Gateway (REST + WebSocket)            │   │
│  └──────────────────────────────────┬─────────────────────┘   │
│                                     │                           │
│  ┌──────────────────────────────────▼─────────────────────┐   │
│  │                Application Load Balancer                │   │
│  └──────────────────────────────────┬─────────────────────┘   │
│                                     │                           │
│  ┌──────────────────────────────────▼─────────────────────┐   │
│  │         ECS Fargate / Lambda Functions                  │   │
│  │  [Auth] [Prescription] [Pharmacy] [Lab] [Patient]      │   │
│  └──────────────────────────────────┬─────────────────────┘   │
│                                     │                           │
│  ┌──────────────┬──────────────────┴──────────────┬─────────┐ │
│  │              │                                  │         │ │
│  ▼              ▼                                  ▼         ▼ │
│ ┌────┐    ┌─────────┐    ┌──────────┐      ┌──────────┐     │
│ │RDS │    │DynamoDB │    │    S3    │      │ElastiCache│    │
│ │(PG)│    │         │    │(Documents)│      │  (Redis)  │    │
│ └────┘    └─────────┘    └──────────┘      └──────────┘     │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              AI/ML Processing Layer                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌────────────────┐        │  │
│  │  │ Textract │  │Rekognition│  │   SageMaker    │        │  │
│  │  │   (OCR)  │  │  (Image)  │  │ (ML Training)  │        │  │
│  │  └──────────┘  └──────────┘  └────────────────┘        │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              Analytics & Monitoring                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌────────────────┐        │  │
│  │  │QuickSight│  │CloudWatch│  │   Kinesis      │        │  │
│  │  │(Analytics)│  │(Logging) │  │ (Streaming)    │        │  │
│  │  └──────────┘  └──────────┘  └────────────────┘        │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              IoT Device Management                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌────────────────┐        │  │
│  │  │IoT Core  │  │IoT Device│  │  IoT Analytics │        │  │
│  │  │  (MQTT)  │  │ Registry │  │                │        │  │
│  │  └──────────┘  └──────────┘  └────────────────┘        │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │ HTTPS/MQTT
                              │
                    ┌─────────┴─────────┐
                    │  Smart Devices    │
                    │  (Edge Layer)     │
                    └───────────────────┘
```

### Service-Specific Architecture

**API Gateway Configuration**:
```yaml
API Gateway:
  Type: REST API
  Authentication: JWT Bearer Token
  Rate Limiting: 1000 requests/second per API key
  Throttling: Burst 2000, Rate 1000
  CORS: Enabled for web clients
  
  Endpoints:
    - /api/v1/auth/*          → Lambda (Auth Service)
    - /api/v1/prescriptions/* → ECS Fargate (Prescription Service)
    - /api/v1/pharmacy/*      → ECS Fargate (Pharmacy Service)
    - /api/v1/lab/*           → ECS Fargate (Lab Service)
    - /api/v1/patients/*      → ECS Fargate (Patient Service)
    - /api/v1/analytics/*     → Lambda (Analytics Service)
  
  WebSocket API:
    - /ws/devices             → IoT Core (Device communication)
    - /ws/notifications       → Lambda (Real-time notifications)
```

**Compute Layer**:
```yaml
ECS Fargate Clusters:
  Prescription Service:
    CPU: 1 vCPU
    Memory: 2 GB
    Min Tasks: 2
    Max Tasks: 20
    Auto Scaling: Target CPU 70%
    
  Pharmacy Service:
    CPU: 0.5 vCPU
    Memory: 1 GB
    Min Tasks: 2
    Max Tasks: 10
    Auto Scaling: Target CPU 70%
    
  Lab Service:
    CPU: 0.5 vCPU
    Memory: 1 GB
    Min Tasks: 2
    Max Tasks: 10
    Auto Scaling: Target CPU 70%
    
  Patient Service:
    CPU: 1 vCPU
    Memory: 2 GB
    Min Tasks: 2
    Max Tasks: 15
    Auto Scaling: Target CPU 70%

Lambda Functions:
  Auth Service:
    Runtime: Node.js 20.x
    Memory: 512 MB
    Timeout: 10 seconds
    Concurrency: 100
    
  OCR Trigger:
    Runtime: Python 3.11
    Memory: 1024 MB
    Timeout: 30 seconds
    Trigger: S3 upload event
    
  Analytics Aggregation:
    Runtime: Python 3.11
    Memory: 2048 MB
    Timeout: 300 seconds
    Schedule: Every 1 hour (CloudWatch Events)
```

**Storage Layer**:
```yaml
Amazon RDS (PostgreSQL):
  Instance: db.r6g.xlarge
  Storage: 500 GB SSD (gp3)
  Multi-AZ: Enabled
  Backup: Automated daily, 7-day retention
  Read Replicas: 2 (for analytics queries)
  Encryption: AES-256 at rest
  
Amazon DynamoDB:
  Tables:
    - DeviceSyncQueue (On-demand capacity)
    - OCRProcessingQueue (Provisioned: 100 RCU, 50 WCU)
    - HealthAnalytics (On-demand capacity)
  Point-in-time Recovery: Enabled
  Encryption: AWS managed keys
  Global Tables: Disabled (single region)
  
Amazon S3:
  Buckets:
    - healthcare-prescriptions-images
      Storage Class: S3 Standard
      Lifecycle: Transition to Glacier after 90 days
      Versioning: Enabled
      Encryption: SSE-S3
      
    - healthcare-lab-reports
      Storage Class: S3 Standard
      Lifecycle: Transition to Glacier after 180 days
      Versioning: Enabled
      Encryption: SSE-S3
      
    - healthcare-ml-training-data
      Storage Class: S3 Standard
      Lifecycle: Delete after 365 days
      Versioning: Disabled
      Encryption: SSE-KMS
      
ElastiCache (Redis):
  Node Type: cache.r6g.large
  Cluster Mode: Enabled
  Replicas: 2
  Use Cases:
    - Session storage
    - API response caching
    - Rate limiting counters
```


**IoT Device Management**:
```yaml
AWS IoT Core:
  Protocol: MQTT over TLS 1.3
  Device Registry: 10,000 devices
  Device Shadows: Enabled for offline state sync
  
  Topics:
    - devices/{deviceId}/prescriptions/upload
    - devices/{deviceId}/sync/request
    - devices/{deviceId}/sync/response
    - devices/{deviceId}/status
    
  Rules Engine:
    - Rule: Prescription Upload
      SQL: SELECT * FROM 'devices/+/prescriptions/upload'
      Action: Invoke Lambda (Process Prescription)
      
    - Rule: Device Status
      SQL: SELECT * FROM 'devices/+/status'
      Action: Store in DynamoDB (Device Status Table)
      
    - Rule: Sync Request
      SQL: SELECT * FROM 'devices/+/sync/request'
      Action: Invoke Lambda (Sync Handler)
  
  Device Certificates:
    Type: X.509 certificates
    Rotation: Every 365 days
    Provisioning: Just-in-time registration

AWS IoT Device Defender:
  Audit: Daily security audits
  Detect: Anomaly detection for device behavior
  Alerts: SNS notifications for security violations
```

**AI/ML Services**:
```yaml
Amazon Textract:
  API: Async document analysis
  Features:
    - Text extraction
    - Form data extraction
    - Table detection
  Usage: Initial OCR for handwritten prescriptions
  
Amazon Rekognition:
  API: Custom labels
  Use Case: Handwriting quality assessment
  Training: Custom model for prescription validation
  
Amazon SageMaker:
  Notebook Instances: ml.t3.xlarge (for development)
  
  Training Jobs:
    - OCR Improvement Model
      Instance: ml.p3.2xlarge
      Framework: PyTorch
      Input: S3 (corrected prescription images)
      Output: S3 (trained model artifacts)
      
  Endpoints:
    - Handwriting Recognition
      Instance: ml.m5.xlarge
      Min Instances: 2
      Max Instances: 10
      Auto Scaling: Target invocations 1000/min
      
    - Medicine Demand Forecasting
      Instance: ml.m5.large
      Min Instances: 1
      Max Instances: 5
      Auto Scaling: Target invocations 500/min
  
  Model Registry:
    Versioning: Enabled
    Approval: Manual approval for production
    Monitoring: Model drift detection
```

**Analytics and Monitoring**:
```yaml
Amazon QuickSight:
  Edition: Enterprise
  Users: 50 (Government and Pharma Analysts)
  
  Datasets:
    - Disease Trends (from RDS read replica)
    - Medicine Demand (from DynamoDB)
    - Regional Health Metrics (from S3)
  
  Dashboards:
    - Disease Prevalence by Region
    - Medicine Consumption Trends
    - Pharmacy Shortage Analysis
    - Lab Test Volume Metrics
  
  Refresh Schedule: Every 6 hours
  Embedding: Enabled for web application
  
Amazon CloudWatch:
  Metrics:
    - API Gateway request count and latency
    - ECS task CPU and memory utilization
    - Lambda invocation count and errors
    - RDS connections and query performance
    - DynamoDB read/write capacity
    - S3 request metrics
    
  Logs:
    - Application logs (retention: 30 days)
    - API Gateway access logs (retention: 90 days)
    - Lambda execution logs (retention: 14 days)
    - VPC Flow Logs (retention: 7 days)
    
  Alarms:
    - High error rate (> 5%)
    - High latency (> 2 seconds)
    - Low disk space (< 20%)
    - Failed health checks
    - Unusual API traffic patterns
    
  Dashboards:
    - System Health Overview
    - API Performance Metrics
    - Database Performance
    - Cost Monitoring

Amazon Kinesis:
  Data Streams:
    - Prescription Events Stream
      Shards: 5
      Retention: 24 hours
      Consumers: Analytics Lambda, ML Training
      
    - Pharmacy Transaction Stream
      Shards: 3
      Retention: 24 hours
      Consumers: Inventory Service, Analytics
      
  Firehose:
    - Delivery Stream: Healthcare Events
      Source: Kinesis Data Stream
      Destination: S3 (for long-term analytics)
      Buffer: 5 MB or 300 seconds
      Compression: GZIP
```

