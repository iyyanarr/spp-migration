# SPP Console Migration — Strategic Plan

**Date:** 2026-04-09  
**Author:** Friday (AI Assistant)  
**Status:** Strategic Plan for Approval

---

## Executive Summary

This document outlines a strategic plan to migrate all remaining manufacturing processes from the legacy SPP system (`spp15.local`) to the Shop Floor Console (`sppconsole.local`) with parallel sync to the new Ops ERP (`2526spp.local`).

**Current State:**
- **Live (2 processes):** MIXING_PROCESS, COMPOUND_INSPECTION
- **Partial (9 processes):** UI scaffolding exists but integration incomplete
- **Broken (3 processes):** Critical bugs prevent functionality
- **Not Started (~11 processes):** Full migration needed

**Target State:**
- All 20+ processes fully functional on console with parallel sync to both ops and legacy

---

## Sheeting Process (Material Transfer) — Dependency Analysis

This section details the exact dependencies required to port the Material Transfer process (specifically "Transfer Compound to Sheeting Warehouse" type).

### Primary DocType

| DocType | Location | Purpose |
|---------|----------|---------|
| **Material Transfer** | `shree_polymer_custom_app/.../doctype/material_transfer/` | Main DocType - manages internal movement of compounds between warehouses |

### 3 Transfer Types in Material Transfer

| Type | Creates on Submit | Usage |
|------|-------------------|-------|
| Transfer Batches to Mixing Center | Stock Entry OR Delivery Note | Moving raw materials for mixing |
| **Transfer Compound to Sheeting Warehouse** | **Stock Entry (Repack) + serial numbers** | **Sheeting process - our focus** |
| Final Batch Mixing | TBD | Final stage mixing |

### Dependent DocTypes Required

| DocType | Purpose | Key Fields |
|---------|---------|------------|
| **Sheeting Clip** | Master data for clips used in sheeting | clip_name, barcode_text, barcode |
| **Sheeting Clip Mapping** | Links clips to Material Transfer (child table) | sheeting_clip |
| **Item Clip Mapping** | Maps compound to clip, tracks release status | compound, sheeting_clip, is_retired, spp_batch_number, qty |
| **Warming Batch Serial No** | Generates unique serials for sheeting output | serial_no, spp_batch_number, compound, sheeting_clips |
| **Stock Entry** | Created on submit (Repack type for sheeting) | items, purpose=Repack |
| **SPP Settings** | Configuration - default warehouses | default_sheeting_warehouse, default_cut_bit_warehouse |
| **Item** | Master data - stores cut bit percentage | cut_bit_percentage |

### Legacy API Functions to Port

| Function | Purpose |
|----------|---------|
| `validate_spp_batch_no()` | Validates scanned batch barcode, checks stock in source warehouse |
| `validate_sheeting_clips()` | Validates all clips have is_retired=0 |
| `create_sheeting_stock_entry()` | Creates Stock Entry (Repack), handles cut bit logic |
| `generate_w_serial_no()` | Generates warming batch serials: `{spp_batch_number}-{serial_no}` |

### Console Components Needed

| Component | Status | Issue |
|-----------|--------|-------|
| SheetingProcessEntry.tsx | ✅ Exists (beta) | 3 bugs to fix |
| validate_sheeting_barcode() | ✅ Exists | Needs testing |
| validate_sheeting_clip() | ✅ Exists | Needs testing |
| create_sheeting_transfer() | ✅ Exists | Has hardcoded exception bug |

### Missing Integration Points

1. **Console Process Template** - needs SHEETING_PROCESS template
2. **Legacy Bridge Mapping** - no mapping exists for SHEETING_PROCESS
3. **Ops DocTypes** - likely needs Delivery Challan Receipt or equivalent on ops side

### Field Mapping Required (Legacy Sync Mapping)

| Console Field | Legacy Field | Notes |
|---------------|--------------|-------|
| sheeting_data.posting_date | transfer_date | |
| sheeting_data.employee | employee | Must validate Blanker designation |
| sheeting_data.source_warehouse | source_warehouse | Default: U3-Store - SPP INDIA |
| sheeting_data.target_warehouse | target_warehouse | From SPP Settings |
| sheeting_data.batches[] | batches | Child table: Material Transfer Item |
| sheeting_data.sheeting_clips[] | sheeting_clip | Child table: Sheeting Clip Mapping |
| sheeting_data.use_cut_bit | use_cut_bit | |
| sheeting_data.cutbit_qty | cutbit_qty | Calculated from item.cut_bit_percentage |

### Child Table Mappings

**Material Transfer Item → Material Transfer Item:**
| Field | Maps To |
|-------|---------|
| item_code | item_code |
| batch_no | batch_no |
| spp_batch_no | spp_batch_number |
| scan_barcode | scan_barcode |
| qty | qty |
| is_cut_bit_item | is_cut_bit_item |

**Sheeting Clip Mapping (console) → Sheeting Clip Mapping (legacy):**
| Field | Maps To |
|-------|---------|
| sheeting_clip | sheeting_clip |

---

## Process Inventory & Current Status

### Category A: Live & Working ✅

| Process | Legacy DocType | Console Component | API | Bridge Mapping | Status |
|---------|---------------|-------------------|-----|----------------|--------|
| MIXING_PROCESS | Delivery Challan Receipt | MixingProcessEntry.tsx | submit_mixing_process | ✅ | 🟢 Live |
| COMPOUND_INSPECTION | Compound Inspection | CompoundInspectionEntry.tsx | submit_compound_inspection | ✅ | 🟢 Live |

### Category B: Broken — Needs Immediate Fix 🔴

| Process | Legacy DocType | Console Component | Issue | Fix Required |
|---------|---------------|-------------------|-------|--------------|
| SHEETING_PROCESS | Material Transfer | SheetingProcessEntry.tsx | 3 bugs: hardcoded exception, role mismatch, wrong stock entry type | Fix api.py bugs |
| BLANK BIN INWARD | Blank Bin Inward Entry | BlankBinInwardEntry.tsx | 4 bugs: no submit flow, empty data, no validation, no cut-bit | Rebuild submit flow |
| BLANK BIN ISSUE | Blank Bin Issue | BlankBinIssueEntry.tsx | 4 bugs: wrong DocType, missing template, date not wired | Fix validation + template |

### Category C: Partial — Integration Incomplete 🟡

| Process | Legacy DocType | Console Component | API | Gap |
|---------|---------------|-------------------|-----|-----|
| COMPOUND_DEVIATION | — (new) | CompoundDeviationEntry.tsx | Partial | No legacy equivalent |
| CUTBIT TRANSFER | Cut Bit Transfer | CutbitTransferEntry.tsx | validate_cutbit_clip, validate_cutbit_qty | No bridge mapping |
| BLANKING DC | Blanking DC Entry | BlankingDcEntry.tsx | create_blanking_entry | No bridge mapping |
| WORK PLAN | Work Planning | WorkPlanEntry.tsx | get_workplan_items, get_workstations | No bridge mapping |
| BIN MOVEMENT | Bin Movement | BinMovementEntry.tsx | get_bin_details, move_bin | No bridge mapping |
| QUALITY INSPECTION | Inspection Entry | QualityInspectionEntry.tsx | upload_quality_file | No bridge mapping |
| PURCHASE RECEIPT | Purchase Receipt | PurchaseReceiptEntry.tsx | get_purchase_orders, create_purchase_receipt | New flow |
| BULK CLIP RELEASE | Bulk Clip Release | BulkClipReleaseEntry.tsx | validate_bulk_clip | No API wired |
| ADDON WORK PLAN | Add On Work Planning | AddonWorkPlan.tsx | — | No API at all |
| MATERIAL TRANSFER | Material Transfer | (manual) | validate_sheeting_barcode, create_sheeting_transfer | Partial |

### Category D: Not Started — Needs Full Migration ⚪

| Process | Legacy DocType | Console Component | Priority |
|---------|---------------|-------------------|----------|
| DESPATCH TO U1 | Despatch To U1 Entry | — | High |
| RECEIVE DEFLASHING | Receive Deflashing Entry | — | High |
| DEFLASHING DESPATCH | Deflashing Despatch Entry | — | Medium |
| MOULDING PRODUCTION | Moulding Production Entry | — | High |
| INSPECTION ENTRY | Inspection Entry | — | Medium |
| PACKING | Packing | — | Low |
| SUB LOT CREATION | Sub Lot Creation | — | Low |
| LOT RESOURCE TAGGING | Lot Resource Tagging | — | Low |
| DISCREPANCY REPORT | Discrepancy Report | — | Low |
| INCOMING/LINE/LOT INSPECTION | Various | — | Low |
| PHYSICAL STOCK ENTRY | Physical Stock Entry | — | Low |
| DESPATCHED MATERIAL RETURN | Despatched Material Return Entry | — | Low |

---

## Migration Dependencies

Each process requires 4 components to work in parallel sync:

```mermaid
flowchart TD
    A[Console Component<br/>React TSX] --> B[Console API<br/>api.py]
    B --> C[Ops DocTypes<br/>process_transaction]
    C --> D[Legacy Bridge<br/>sync_process_transaction]
    D --> E[Legacy DocType<br/>on spp15]
    
    B --> F[Console Process Template<br/>Template Config]
    C --> G[Legacy Sync Mapping<br/>Field Mappings]
```

### Component Breakdown

| Component | Location | Purpose |
|-----------|----------|----------|
| Console Component | `shree_polymer_console/dash/src/components/processes/` | React UI for shop floor |
| Console API | `shree_polymer_console/shree_polymer_console/api.py` | Payload validation, submission |
| Console Process Template | `shree_polymer_console/.../doctype/console_process_template/` | Defines workflow config |
| Ops Transaction Engine | `shree_polymer_ops/shree_polymer_ops/api.py` | Creates native ops DocTypes |
| Legacy Bridge Sync | `shree_polymer_legacy_bridge/sync_api.py` | Syncs to legacy |
| Legacy Sync Mapping | `shree_polymer_legacy_bridge/.../doctype/legacy_sync_mapping/` | Field transformation config |

---

## Sheeting Process Migration — Detailed Steps

### Step 1: Fix Console API Bugs

**File:** `shree_polymer_console/shree_polymer_console/api.py`

| Bug # | Issue | Fix |
|-------|-------|-----|
| 1 | Hardcoded exception in create_sheeting_transfer() | Remove debug exception, implement actual logic |
| 2 | Role mismatch - checks 'Mixing Operator' | Change to 'Blanker' designation |
| 3 | Wrong stock entry type - sends 'Material Transfer' | Change to 'Repack' (or confirm with business) |

### Step 2: Verify Console Component

**File:** `shree_polymer_console/dash/src/components/processes/SheetingProcessEntry.tsx`

- Confirm UI flow: scan batch → enter qty → scan clips → preview → submit
- Verify payload structure matches legacy expectations
- Test barcode validation chain

### Sheeting Clip & Item Clip Mapping - Sync Architecture

#### Current State: These DocTypes Are NOT in Master Sync

Looking at `sync_handler.py` lines 390-412, the current sync configuration syncs:
- Item Group, UOM, Warehouse, Item, Workstation, Operation
- BOM, Employee, User
- Quality Parameters, Inspection Templates
- Batch, Mould Specification
- Item Bin Mapping, Asset, Blanking Bin

**Sheeting Clip** and **Item Clip Mapping** are **NOT** currently synced from Ops to Console.

#### Where the DocTypes Currently Exist

| DocType | Location | Status |
|---------|----------|--------|
| Sheeting Clip | Legacy (spp15.local) | ✅ Exists - master data in legacy |
| Sheeting Clip Mapping | Legacy (spp15.local) | ✅ Exists - child table in Material Transfer |
| Item Clip Mapping | Legacy (spp15.local) | ✅ Exists - tracks clip usage |
| Warming Batch Serial No | Legacy (spp15.local) | ✅ Exists - serial generation |

#### Option 1: Keep Master Data in Legacy (Recommended for MVP)

For parallel sync, the simplest approach is:

```
┌─────────────────────────────────────────────────────────────────────┐
│                      MASTER DATA SYNC ARCHITECTURE                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  LEGACY (spp15.local)          OPS (2526spp.local)    CONSOLE        │
│  ───────────────────          ───────────────────    ─────────        │
│       │                                                    │         │
│       │  Master data (Items, Employees,                  │         │
│       │  Warehouses, etc.)                               │         │
│       │        │                                          │         │
│       │        ▼                                          │         │
│       │  ───────────────────────────────────────────────  │         │
│       │           OPS syncs to CONSOLE via                │         │
│       │           sync_handler.sync_master_data()         │         │
│       │  ───────────────────────────────────────────────  │         │
│       │                                          ▼         │
│       │                                    Console caches         │
│       │                                    master data locally      │
│       │                                                    │         │
│       │                                              ▼              │
│       │                                    UI validates against     │
│       │                                    console-local data       │
│       │                                                    │         │
│       │  Sheeting Clip validation:                        │         │
│       │  API calls console API → reads from console DB    │         │
│       │  (needs Sheeting Clip synced OR read from legacy)│         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Implementation Options:**

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| **A** | Sync from Legacy directly | No architecture change | Console can't reach legacy directly in parallel setup |
| **B** | Add to Ops master sync | Single source of truth in Ops | Need to create DocTypes in Ops first |
| **C** | Add to Console sync from Legacy | Works with current setup | Legacy becomes required dependency |

#### Solution: Add Sheeting Clip & Item Clip Mapping to Master Sync

**Step 1:** Create these DocTypes in Ops (if they don't exist)
- Sheeting Clip (master)
- Item Clip Mapping (master)

**Step 2:** Add to sync configurations in Console Device Settings

**Step 3:** Add processor functions in sync_handler.py:

```python
# In sync_handler.py processor_map:
"Sheeting Clip": _sync_sheeting_clips,
"Item Clip Mapping": _sync_item_clip_mapping,
```

#### How UI Validations Work

For the Sheeting Process UI:

1. **Clip Scanning** → `validate_sheeting_clip(clip_barcode)` in api.py
2. This function queries: `frappe.get_all("Sheeting Clip", ...)` 
3. The data must exist in console's local database
4. Therefore: Sheeting Clip **must be synced** to console

**Current API in console api.py (lines 2065-2103):**
```python
@frappe.whitelist()
def validate_sheeting_clip(clip_barcode: str):
    # Looks up Sheeting Clip by barcode_text
    # Returns clip details if found
    # Then validates Item Clip Mapping exists
```

This API function requires Sheeting Clip data to exist in the console database - either synced from Ops or directly from legacy.

#### Required Sync Configuration

In `Console Device Settings` → Sync Configurations, add:

| Sync DocType | Sync Priority | Is Enabled |
|--------------|---------------|------------|
| Sheeting Clip | 10 | Yes |
| Item Clip Mapping | 10 | Yes |
| Warming Batch Serial No | 5 | Yes (optional for history) |

### Step 3: Create Console Process Template

**Location:** Console site - Console Process Template DocType

```json
{
  "process_name": "Sheeting Process",
  "process_code": "SHEETING_PROCESS",
  "entry_role": "Blanker",
  "source_warehouse": "U3-Store - SPP INDIA",
  "target_warehouse": "Sheeting Warehouse",
  "is_active": 1,
  "actions": [
    {"doctype": "Stock Entry", "purpose": "Repack"},
    {"doctype": "Item Clip Mapping", "action": "create"}
  ]
}
```

### Step 4: Create Legacy Sync Mapping

**Location:** Legacy site - Legacy Sync Mapping DocType

| console_field | legacy_field | is_child_table | condition |
|---------------|--------------|----------------|-----------|
| sheeting_data.posting_date | transfer_date | No | |
| sheeting_data.employee | employee | No | |
| sheeting_data.source_warehouse | source_warehouse | No | WAREHOUSE_MAP |
| sheeting_data.target_warehouse | target_warehouse | No | WAREHOUSE_MAP |
| sheeting_data.use_cut_bit | use_cut_bit | No | |
| sheeting_data.cutbit_qty | cutbit_qty | No | |
| sheeting_data.batches | batches | Yes | |
| sheeting_data.sheeting_clips | sheeting_clip | Yes | |

**Child Table: batches → Material Transfer Item**
| console_field | legacy_field |
|---------------|--------------|
| item_code | item_code |
| batch_no | batch_no |
| spp_batch_no | spp_batch_number |
| scan_barcode | scan_barcode |
| qty | qty |
| is_cut_bit_item | is_cut_bit_item |

### Step 5: Verify/Implement Legacy Bridge Sync

**File:** `shree_polymer_legacy_bridge/sync_api.py`

- Ensure SHEETING_PROCESS process_type is handled
- Verify field transformation logic
- Add process-specific enrichment if needed (like populate_dc_receipt_fields for MIXING_PROCESS)
- Test: console submit → legacy Material Transfer created

### Step 6: Verify Legacy on_submit Logic

**File:** `shree_polymer_custom_app/.../doctype/material_transfer/material_transfer.py`

The legacy Material Transfer's on_submit should handle:
1. `create_sheeting_stock_entry()` - Creates Stock Entry (Repack)
2. `generate_w_serial_no()` - Creates warming batch serial numbers
3. Item Clip Mapping entries - Created automatically

This should work automatically once legacy receives the Material Transfer via bridge.

### Step 7: Test End-to-End Flow

```
1. Submit from Console (sppconsole.local)
   └─ Payload: sheeting_data{ batches[], clips[], employee, qty }
   
2. Console API processes
   └─ Validates, builds transaction payload
   └─ POST to Ops (2526spp.local)
   
3. Ops creates DocTypes
   └─ Likely: Delivery Challan Receipt or Stock Entry
   └─ Calls legacy_bridge sync
   
4. Legacy Bridge syncs
   └─ Creates Material Transfer on spp15.local
   └─ Sets field mappings
   └─ Inserts + Submits
   
5. Legacy Material Transfer on_submit fires
   └─ create_sheeting_stock_entry()
   └─ Generates Warming Batch Serial No
   └─ Creates Item Clip Mapping entries
```

---

## Recommended Migration Order

### Phase 1: Fix Broken Processes (Week 1-2)

**Rationale:** These have existing UI scaffolding, just need bug fixes. Quick wins.

```
1. Fix SHEETING_PROCESS (3 bugs)
   - Remove hardcoded exception in api.py
   - Change role from 'Mixing Operator' to 'Blanker'
   - Fix stock entry type from 'Material Transfer' to 'Repack'
   - Create Legacy Sync Mapping for SHEETING_PROCESS

2. Fix BLANK BIN INWARD (4 bugs)
   - Implement handleSubmit with API call
   - Fix validate_blank_bin to return data
   - Add operator validation
   - Implement cut-bit warehouse flow

3. Fix BLANK BIN ISSUE (4 bugs)
   - Fix validate_job_card to use correct DocType
   - Add BLANK_BIN_ISSUE Console Process Template
   - Wire date picker to payload

4. Add Legacy Bridge Mappings
   - Create mapping entries for all 3 fixed processes
   - Test end-to-end flow
```

### Phase 2: Stabilize Partial Processes (Week 3-4)

**Rationale:** These have UI + API but no bridge mapping. Bridge them to complete.

```
5. Add Bridge Mappings (7 processes)
   - CUTBIT TRANSFER → Cut Bit Transfer
   - BLANKING DC → Blanking DC Entry
   - WORK PLAN → Work Planning
   - BIN MOVEMENT → Bin Movement
   - QUALITY INSPECTION → Inspection Entry
   - BULK CLIP RELEASE → Bulk Clip Release
   - MATERIAL TRANSFER → Material Transfer

6. Complete ADDON WORK PLAN
   - Implement API functions
   - Create Console Process Template
```

### Phase 3: Migrate High-Priority New Processes (Week 5-8)

**Rationale:** Shop floor critical flows.

```
7. DESPATCH TO U1 Entry
   - Analyze legacy DocType
   - Create console component
   - Build API functions
   - Configure bridge mapping

8. RECEIVE DEFLASHING Entry
   - Analyze legacy DocType
   - Create console component
   - Build API functions
   - Configure bridge mapping

9. MOULDING PRODUCTION Entry
   - Analyze legacy DocType
   - Create console component
   - Build API functions
   - Configure bridge mapping
   - Note: Complex serial/batch generation
```

### Phase 4: Migrate Remaining Processes (Week 9+)

```
10. DEFLASHING DESPATCH Entry
11. INSPECTION ENTRY
12. PACKING
13. SUB LOT CREATION
14. LOT RESOURCE TAGGING
15. DISCREPANCY REPORT
16. INCOMING/LINE/LOT INSPECTION
17. PHYSICAL STOCK ENTRY
18. DESPATCHED MATERIAL RETURN
```

---

## Technical Requirements Per Process

### 1. Console Component (React)

```typescript
interface ProcessComponent {
  // Required hooks
  useProcessTemplate: Load template from ops
  useERPAuth: Validate operator via frappe-react-sdk
  useMasterData: Load BOM, items, batches, clips
  
  // Standard steps
  Step 1: Scan/Enter Employee (validate role/designation)
  Step 2: Scan Batch/Barcode (validate against warehouse)
  Step 3: Enter Quantity (validate ≤ available)
  Step 4: Scan Clips (indefinite until submit, validate released)
  Step 5: Preview Payload
  Step 6: Submit
  
  // Output: generatePayload()
}
```

### 2. Console API Function

```python
@frappe.whitelist()
def submit_<process>(payload: dict) -> dict:
    # 1. Validate payload structure
    # 2. Validate operator role
    # 3. Validate items/batches/clips
    # 4. Build transaction payload
    # 5. Call ops process_transaction
    # 6. Return result
```

### 3. Console Process Template

```json
{
  "process_name": "SHEETING_PROCESS",
  "process_code": "SHEETING_PROCESS",
  "entry_role": "Blanker",
  "source_warehouse": "U3-Store - SPP INDIA",
  "target_warehouse": "Sheeting Warehouse",
  "actions": [
    {"doctype": "Stock Entry", "purpose": "Repack"},
    {"doctype": "Item Clip Mapping", "action": "create"}
  ]
}
```

### 4. Legacy Sync Mapping

```json
{
  "console_process_code": "SHEETING_PROCESS",
  "legacy_doctype": "Material Transfer",
  "field_mappings": [
    {"console_field": "sheeting_data.posting_date", "legacy_field": "transfer_date"},
    {"console_field": "sheeting_data.employee", "legacy_field": "employee"},
    {"console_field": "sheeting_data.batches", "legacy_field": "batches", "is_child_table": true}
  ]
}
```

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Beta branch not production-ready | High | Fix critical bugs first, don't rely on beta |
| Bridge mapping complexity | Medium | Use MIXING_PROCESS as template, document all field paths |
| Serial/Batch generation | High | Follow legacy on_submit patterns exactly |
| Stock divergence | Medium | Use standard stock controller, avoid raw SQL |
| Parallel sync failures | High | Implement idempotency checks, monitor logs |

---

## Open Decisions to Resolve

From documentation analysis, these decisions need business input:

| # | Decision | Current State | Options |
|---|----------|---------------|---------|
| 1 | Stock Entry Type for Sheeting | Broken (Repack vs Manufacture) | Repack (legacy), Manufacture (template) |
| 2 | Batch Output Naming | New serial vs keep original | `{spp_batch}-{serial}` vs keep batch |
| 3 | Clip Tagging Persistence | Separate DocType vs embedded | Item Clip Mapping vs SE child table |
| 4 | Employee Role Filter | Missing Blanker filter | Add designation lookup in employee scan |

### Sheeting-Specific Open Decisions

Based on the legacy code analysis, these decisions need confirmation:

| # | Decision | Legacy Behavior | Recommendation |
|---|----------|-----------------|-----------------|
| 1 | **Stock Entry Type** | Creates "Repack" type | Use "Repack" to match legacy |
| 2 | **Serial Generation** | Creates new: `{spp_batch}-{serial}` | Keep same pattern |
| 3 | **Cut Bit Handling** | Uses default_cut_bit_warehouse from SPP Settings | Use same settings |
| 4 | **Clip Release** | Sets is_retired=1 on use | Keep same logic |
| 5 | **Multi-batch vs Single** | Can handle multiple batches per MT | Console does single batch - simplify |

---

## Verification Checklist

For each migrated process, verify:

```
□ Console component renders correctly
□ Employee scan validates role/designation
□ Batch/barcode scan validates against warehouse
□ Quantity validation works (≤ available)
□ Clip scanning works (indefinite until submit)
□ Payload preview shows correct data
□ Submit creates ops DocType
□ Submit creates legacy DocType via bridge
□ Idempotency prevents duplicates
□ Real-time update pushed to console
□ Stock balances sync correctly
```

---

## Next Steps

1. **Approve this plan** — confirm migration order and priorities
2. **Begin Phase 1** — fix SHEETING_PROCESS bugs
3. **Create Legacy Sync Mapping** for SHEETING_PROCESS
4. **Test end-to-end** — console → ops → bridge → legacy

---

## Appendix: File Reference

| What | Path |
|------|------|
| Console app | `~/Desktop/spp-bench/apps/shree_polymer_console/` |
| Console React SPA | `shree_polymer_console/dash/src/` |
| Console API | `shree_polymer_console/shree_polymer_console/api.py` |
| Ops app | `~/Desktop/spp-bench/apps/shree_polymer_ops/` |
| Ops Transaction API | `shree_polymer_ops/shree_polymer_ops/api.py` |
| Legacy app | `~/Desktop/spp-bench/apps/shree_polymer_custom_app/` |
| Legacy_bridge app | `~/Desktop/spp-bench/apps/shree_polymer_legacy_bridge/` |
| Bridge engine | `shree_polymer_legacy_bridge/sync_api.py` |
| Process docs | `~/Desktop/spp-bench/spp_process_docs/` |
| Migration docs | `~/Desktop/spp-bench/spp-console-migration/` |
