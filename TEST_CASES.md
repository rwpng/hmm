# QIS Application - Comprehensive Test Cases

## Overview
This document contains comprehensive test cases for the three main modules of the QIS Application:
- **Import Module (IP)**: Import permit applications for importing goods
- **Inspection Module**: Inspection certificate requests
- **Consignment Module**: Consignment certificate applications

### Test Case Format
Each test case includes:
- **TC-ID**: Unique test case identifier
- **Module**: Which module(s) this test applies to
- **Category**: Functional, Security, Validation, or Edge-Case
- **Title**: Brief description of what is being tested
- **Preconditions**: State required before test execution
- **Steps**: Numbered test execution steps
- **Expected Results**: What should happen after each step
- **Notes**: Additional information or related test cases

---

## PART 1: IMPORT MODULE TEST CASES

### Section 1.1: Application Creation & Draft Management

#### TC-IP-001: Create Import Permit Application - Happy Path
- **Module**: Import
- **Category**: Functional
- **Title**: User successfully creates and saves a new import permit application as draft
- **Preconditions**:
  - User is logged in as public user (importer)
  - At least one exporter company has been registered in the system
  - User is on the "Create Import Permit" page
- **Steps**:
  1. Click "New Application" button
  2. Select an exporter company from the dropdown
  3. Enter importer details (name, phone, address)
  4. Select transport type (Air/Sea/Land)
  5. Select entry point appropriate for the transport type
  6. Enter ETA (future date)
  7. Click "Save as Draft"
- **Expected Results**:
  - Application is saved to database with status "draft"
  - Application receives a unique UUID identifier
  - User is redirected to the application detail page
  - "Saved successfully" message appears
  - Application appears in user's draft list

#### TC-IP-002: Cancel Import Permit Creation
- **Module**: Import
- **Category**: Functional
- **Title**: User cancels application creation without saving
- **Preconditions**:
  - User is on the import permit creation form (no data saved)
  - Form has unsaved changes (optional field populated)
- **Steps**:
  1. Enter partial application details
  2. Click "Cancel" button
- **Expected Results**:
  - Application is not saved
  - User is redirected back to applications list
  - No confirmation dialog appears (since no save)

#### TC-IP-003: Edit Saved Draft Application
- **Module**: Import
- **Category**: Functional
- **Title**: User edits a previously saved draft application
- **Preconditions**:
  - User has an import permit application in "draft" status
- **Steps**:
  1. Navigate to the draft application
  2. Click "Edit" button
  3. Modify exporter selection
  4. Click "Save as Draft"
- **Expected Results**:
  - Changes are persisted to database
  - Application status remains "draft"
  - Last modified timestamp is updated
  - No duplicate application is created

#### TC-IP-004: Abandon Draft and Start New
- **Module**: Import
- **Category**: Functional
- **Title**: User abandons a draft and creates a new application
- **Preconditions**:
  - User has a draft application
- **Steps**:
  1. Navigate to applications list
  2. Click "Create New" to start a new application
  3. Verify the old draft is still accessible via "View Drafts"
  4. Begin new application with different details
  5. Save new application as draft
- **Expected Results**:
  - Old draft is preserved and unchanged
  - New application has different UUID
  - New application has its own independent form data
  - Both appear in the applications list

---

### Section 1.2: Consignment Item Management

#### TC-IP-005: Add Single Consignment Item
- **Module**: Import
- **Category**: Functional
- **Title**: User adds a single item to import permit application
- **Preconditions**:
  - Import permit application is open in draft state
  - Application has exporter, importer, transport, and entry point selected
- **Steps**:
  1. Scroll to "Consignment Items" section
  2. Click "Add Item"
  3. Select item/product from consignment dropdown
  4. Enter quantity: 100
  5. Select unit of measurement (kg/liter/unit)
  6. Enter unit price: 50.00
  7. Calculate total value (should auto-populate: 5000.00)
  8. Select purpose from dropdown (e.g., "Commercial Use")
  9. Click "Save Item"
- **Expected Results**:
  - Item is added to the items list
  - Item displays with all entered values
  - Total value is correctly calculated
  - Item can be edited or deleted
  - Application can still be saved as draft

#### TC-IP-006: Add Multiple Consignment Items
- **Module**: Import
- **Category**: Functional
- **Title**: User adds multiple items to a single import permit
- **Preconditions**:
  - Import permit application is in draft state
- **Steps**:
  1. Add first consignment item (see TC-IP-005)
  2. Click "Add Item" again
  3. Select different product
  4. Enter different quantity and price
  5. Save second item
  6. Repeat for third item
  7. Click "Save Application"
- **Expected Results**:
  - All three items appear in the items list
  - Each item has its own row with unique data
  - Total application value is sum of all items
  - All items are persisted when application is saved
  - Items retain order and can be reordered (if feature exists)

#### TC-IP-007: Edit Consignment Item
- **Module**: Import
- **Category**: Functional
- **Title**: User modifies an existing consignment item
- **Preconditions**:
  - Import permit has at least one saved consignment item
- **Steps**:
  1. Click "Edit" on the item row
  2. Change quantity from 100 to 150
  3. Change unit price from 50 to 60
  4. Click "Update Item"
- **Expected Results**:
  - Item is updated with new values
  - Total value recalculates (should be 9000)
  - Changes are persisted when application is saved
  - Item order is preserved
  - No duplicate item is created

#### TC-IP-008: Delete Consignment Item
- **Module**: Import
- **Category**: Functional
- **Title**: User removes a consignment item from the application
- **Preconditions**:
  - Import permit has at least two consignment items
- **Steps**:
  1. Click "Delete" on one of the items
  2. Confirm deletion in modal dialog
- **Expected Results**:
  - Item is removed from the list
  - Other items remain unchanged
  - Total application value updates
  - Deletion is persisted
  - Application status remains "draft"

#### TC-IP-009: Remove All Items and Re-add
- **Module**: Import
- **Category**: Edge-Case
- **Title**: User deletes all items from application and adds new ones
- **Preconditions**:
  - Import permit has multiple items
- **Steps**:
  1. Delete all items from the application
  2. Verify items list is empty
  3. Add new item with different data
  4. Save application
- **Expected Results**:
  - All original items are deleted
  - New item is added successfully
  - Application total value updated correctly
  - No orphaned item records remain in database

---

### Section 1.3: Document/Attachment Upload

#### TC-IP-010: Upload Single Attachment for Item
- **Module**: Import
- **Category**: Functional
- **Title**: User uploads a supporting document for a consignment item
- **Preconditions**:
  - Import permit application is open
  - At least one consignment item exists
  - User has a valid PDF file (< 5MB)
- **Steps**:
  1. Click "Upload Document" on consignment item row
  2. Click "Choose File"
  3. Select a PDF file (Certificate of Origin)
  4. Enter document type/description
  5. Click "Upload"
- **Expected Results**:
  - File is uploaded successfully
  - File appears in attachments list for that item
  - Attachment displays filename and upload timestamp
  - Attachment can be downloaded
  - Attachment can be deleted

#### TC-IP-011: Upload Multiple Attachments
- **Module**: Import
- **Category**: Functional
- **Title**: User uploads multiple documents for the same item
- **Preconditions**:
  - Consignment item exists and is ready for attachments
- **Steps**:
  1. Upload Certificate of Origin (PDF)
  2. Upload Invoice (PDF)
  3. Upload Packing List (PDF)
  4. View the item's attachment list
- **Expected Results**:
  - All three files are uploaded and listed
  - Each file is accessible independently
  - Total file size stays under system limits
  - Files can be downloaded in any order
  - All files persist after application save

#### TC-IP-012: Upload File - Exceeds Size Limit
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to upload a file larger than allowed (>5MB)
- **Preconditions**:
  - User is on the upload dialog
  - File size > 5MB is available
- **Steps**:
  1. Click "Choose File"
  2. Select a large file (> 5MB)
  3. Attempt to upload
- **Expected Results**:
  - Upload is rejected or fails
  - Error message displays: "File size exceeds maximum of 5MB"
  - File is not added to attachments
  - User can try again with smaller file

#### TC-IP-013: Upload File - Invalid Format
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to upload unsupported file type
- **Preconditions**:
  - User is on upload dialog
  - Executable (.exe) or similar file is available
- **Steps**:
  1. Click "Choose File"
  2. Select a .exe file
  3. Attempt to upload
- **Expected Results**:
  - Upload is rejected
  - Error message: "File type not allowed. Accepted formats: PDF, DOC, DOCX, JPG, PNG"
  - File is not saved
  - No security risk occurs

#### TC-IP-014: Download Uploaded Attachment
- **Module**: Import
- **Category**: Functional
- **Title**: User downloads a previously uploaded document
- **Preconditions**:
  - Attachment exists on a consignment item
- **Steps**:
  1. View consignment item with attachments
  2. Click "Download" on the attachment
- **Expected Results**:
  - File begins downloading
  - Downloaded file name and content match original upload
  - File integrity is maintained
  - File opens correctly in appropriate application

#### TC-IP-015: Delete Attachment
- **Module**: Import
- **Category**: Functional
- **Title**: User removes an uploaded document
- **Preconditions**:
  - Item has at least 2 attachments
- **Steps**:
  1. View attachments for item
  2. Click "Delete" on one attachment
  3. Confirm deletion
- **Expected Results**:
  - Attachment is removed from list
  - Other attachments remain
  - File is deleted from storage
  - Application can still be saved

---

### Section 1.4: Application Submission

#### TC-IP-016: Submit Complete Application - Happy Path
- **Module**: Import
- **Category**: Functional
- **Title**: User submits a complete, valid import permit application
- **Preconditions**:
  - Application is in "draft" status
  - All required fields are populated:
    - Exporter selected
    - Importer details entered
    - Transport type selected
    - Entry point selected
    - ETA set (future date)
    - At least one consignment item with attachments
- **Steps**:
  1. Review all application details
  2. Review consignment items and attachments
  3. Click "Submit Application"
  4. Confirm submission in modal/dialog
- **Expected Results**:
  - Application status changes to "submitted"
  - Application receives submission timestamp
  - Confirmation message: "Application submitted successfully"
  - User receives email confirmation
  - Application now visible to internal users for review
  - User cannot edit submitted application

#### TC-IP-017: Submit Application - Missing Required Field
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to submit application with missing required data
- **Preconditions**:
  - Application is in draft state
  - Exporter is NOT selected (required field empty)
  - Other required fields are filled
- **Steps**:
  1. Click "Submit Application"
  2. Review validation message
- **Expected Results**:
  - Submission is blocked
  - Error message identifies missing field: "Please select an exporter"
  - Application status remains "draft"
  - User is shown which fields need completion
  - User can edit and complete the form

#### TC-IP-018: Submit Application - No Consignment Items
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to submit application without any consignment items
- **Preconditions**:
  - Application is in draft with all details filled
  - NO consignment items added
- **Steps**:
  1. Click "Submit Application"
- **Expected Results**:
  - Submission is blocked
  - Error message: "Application must contain at least one consignment item"
  - Application remains in draft state
  - User must add items before submission

#### TC-IP-019: Submit Application - Missing Attachments
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to submit application where items lack required attachments
- **Preconditions**:
  - Application has consignment items
  - At least one item has NO attachments
  - Attachments are required by business rules
- **Steps**:
  1. Click "Submit Application"
  2. Review validation errors
- **Expected Results**:
  - Submission is blocked
  - Error identifies which item(s) lack required documents
  - Message: "Item 'Product A' requires at least one attachment"
  - User can add attachments and resubmit

#### TC-IP-020: Submit Application - ETA in Past
- **Module**: Import
- **Category**: Validation
- **Title**: User attempts to submit with ETA set to a past date
- **Preconditions**:
  - Application ETA is set to yesterday or earlier
- **Steps**:
  1. Attempt to submit application
- **Expected Results**:
  - Submission is blocked
  - Error message: "ETA must be a future date"
  - User must correct ETA to proceed

#### TC-IP-021: Withdraw Submitted Application
- **Module**: Import
- **Category**: Functional
- **Title**: User withdraws a submitted application before approval
- **Preconditions**:
  - Application status is "submitted"
  - Application has not yet been approved by internal staff
  - Application is still "awaiting review" or "in progress"
- **Steps**:
  1. Open the submitted application
  2. Click "Withdraw Application"
  3. Enter reason for withdrawal
  4. Confirm withdrawal
- **Expected Results**:
  - Application status changes to "withdrawn"
  - Withdrawal reason is recorded
  - Timestamp of withdrawal is recorded
  - Application returns to application list with "withdrawn" status
  - Internal users no longer see it in review queue (optionally)

---

### Section 1.5: Permission & Access Control

#### TC-IP-022: User Can Only See Own Applications
- **Module**: Import
- **Category**: Security
- **Title**: User A cannot view applications created by User B
- **Preconditions**:
  - User A is logged in
  - Application X was created by User B
  - Application X has UUID: abc-123-xyz
- **Steps**:
  1. Try to access direct URL: /public/view_application/abc-123-xyz
  2. Attempt to edit User B's draft via direct URL
- **Expected Results**:
  - Access is denied
  - Error message: "Unauthorized - Application not found or you don't have access"
  - User is redirected to their own applications list
  - No application data is leaking to User B

#### TC-IP-023: Exporter Cannot Edit Import Permission (Read-Only)
- **Module**: Import
- **Category**: Security
- **Title**: Exporter user can view but not edit application they exported under
- **Preconditions**:
  - User is logged in as exporter
  - Exporter Company X is selected in an import application
- **Steps**:
  1. Navigate to application using exporter account
  2. Attempt to click "Edit" button
  3. Try to modify application data via direct URL editing
- **Expected Results**:
  - Edit button is disabled or not shown
  - Direct URL edit attempt is rejected
  - Error: "You do not have permission to edit this application"
  - Exporter can view application in read-only mode

#### TC-IP-024: Internal User (Clerk) Can View All Submitted Applications
- **Module**: Import
- **Category**: Security
- **Title**: Internal clerk/staff user can access all submitted applications
- **Preconditions**:
  - User is logged in as internal user (clerk role)
  - Multiple applications have been submitted by different importers
- **Steps**:
  1. Navigate to "All Applications" or "Pending Review" section
  2. View list of applications
  3. Click on an application submitted by another user
  4. View application details
- **Expected Results**:
  - All submitted applications are visible in the list
  - Clerk can view any submitted application
  - Clerk can see importer and exporter details
  - Clerk cannot accidentally access data they shouldn't see

#### TC-IP-025: Public User Cannot Access Draft of Another User
- **Module**: Import
- **Category**: Security
- **Title**: Non-admin public user cannot view drafts created by other public users
- **Preconditions**:
  - User A and User B are both public users
  - User A has a draft application (UUID: draft-x-123)
- **Steps**:
  1. Log in as User B
  2. Try to access URL: /public/view_application/draft-x-123
  3. Try to modify User A's application via form submission
- **Expected Results**:
  - Access denied
  - 403 Forbidden or redirect to own applications
  - User B cannot view User A's data
  - No sensitive data is revealed in error messages

---

### Section 1.6: Entry Point & Transport Type Validation

#### TC-IP-026: Select Valid Entry Point for Selected Transport Type
- **Module**: Import
- **Category**: Validation
- **Title**: User selects appropriate entry point for transport mode
- **Preconditions**:
  - Application form is open
  - Transport Types available: Air, Sea, Land
- **Steps**:
  1. Select Transport Type: "Air"
  2. Click on Entry Point dropdown
  3. Verify only airports are listed
  4. Select "Jomo Kenyatta International Airport"
  5. Change Transport Type to "Sea"
  6. View Entry Point dropdown again
- **Expected Results**:
  - When Transport = Air → Only airports display (e.g., JKIA, MAA)
  - When Transport = Sea → Only seaports display (e.g., Mombasa Port, Dar es Salaam)
  - When Transport = Land → Only land crossings display (e.g., Namanga Border, Malaba Border)
  - Selected entry point is preserved until transport type changes
  - Cannot select air port for sea transport (validation)

#### TC-IP-027: Entry Point Filtered by District/Region
- **Module**: Import
- **Category**: Validation
- **Title**: Available entry points are filtered by district and transport type
- **Preconditions**:
  - Application form is open
  - User's importer address is in Nairobi County
- **Steps**:
  1. Select Transport Type: "Air"
  2. Open Entry Point dropdown
  3. Verify only air ports in Nairobi region appear
  4. Select "Jomo Kenyatta International Airport" (Nairobi)
- **Expected Results**:
  - Entry points listed are relevant to Nairobi area
  - Entry points not in Nairobi are not shown (or marked as filtered out)
  - Can still manually override filtering if allowed
  - Filtering respects both transport type AND district

#### TC-IP-028: Invalid Entry Point Selection Rejected on Submit
- **Module**: Import
- **Category**: Validation
- **Title**: Submission fails if entry point is invalid for selected transport type
- **Preconditions**:
  - Application has all fields filled
  - Somehow entry point and transport type mismatch (manual DB edit or race condition)
- **Steps**:
  1. Attempt to submit application with mismatched transport/entry-point
- **Expected Results**:
  - Server-side validation rejects submission
  - Error message: "Selected entry point is not valid for transport type"
  - Application remains in draft
  - User must correct the mismatch

---

### Section 1.7: Conditions & Restrictions

#### TC-IP-029: Item Subject to Quantity Restriction
- **Module**: Import
- **Category**: Validation
- **Title**: System prevents importing restricted items exceeding quantity limits
- **Preconditions**:
  - Item "Ammunition" has condition: Max 1000 units
  - User is adding this item to application
- **Steps**:
  1. Select "Ammunition" from consignment dropdown
  2. Enter quantity: 2000
  3. Enter other item details
  4. Click "Save Item"
- **Expected Results**:
  - Warning appears: "Quantity exceeds limit of 1000 units for this item"
  - Item is not added OR user must acknowledge override
  - On submission, validation prevents exceeding the limit
  - Application cannot be submitted with violation

#### TC-IP-030: Item Subject to Country Restriction
- **Module**: Import
- **Category**: Validation
- **Title**: Certain items cannot be imported from restricted countries
- **Preconditions**:
  - Item "Pesticide X" has condition: Not from Syria, North Korea
  - Exporter is from Syria
- **Steps**:
  1. Select exporter from Syria
  2. Add item "Pesticide X" to application
  3. Attempt to submit
- **Expected Results**:
  - Warning on submission: "Item 'Pesticide X' cannot be imported from Syria"
  - Submission is blocked
  - User must select different item or different exporter
  - Condition is enforced server-side

#### TC-IP-031: Item Requires Specific Purpose
- **Module**: Import
- **Category**: Validation
- **Title**: Item has restricted purpose options
- **Preconditions**:
  - Item "Medication" has allowed purposes: Medical Use, Research Only
- **Steps**:
  1. Add "Medication" as consignment item
  2. Click on "Purpose" dropdown
  3. Verify only Medical Use and Research appear
- **Expected Results**:
  - Only valid purposes are available in dropdown
  - Cannot select "Commercial Use" for medication
  - System enforces purpose restriction on submission
  - Purpose is recorded and traceable

#### TC-IP-032: Multiple Conditions on Same Item
- **Module**: Import
- **Category**: Validation
- **Title**: Item with multiple conditions must satisfy all
- **Preconditions**:
  - Item has conditions:
    - Max 500 units
    - From approved countries only
    - Medical purpose only
- **Steps**:
  1. Add item with 600 units (violates quantity)
- **Expected Results**:
  - Application fails validation for multiple reasons
  - System reports all violations: quantity, purpose
  - User must fix all issues before submission

---

### Section 1.8: Status Tracking & Workflow

#### TC-IP-033: Application Status Transitions
- **Module**: Import
- **Category**: Functional
- **Title**: Application progresses through correct status states
- **Preconditions**:
  - Newly created application
- **Steps**:
  1. Create and save application → Verify status is "draft"
  2. Submit application → Verify status is "submitted"
  3. Internal user reviews → Status changes to "under review"
  4. Internal user approves → Status changes to "approved"
  5. System generates permit → Status changes to "permit generated"
- **Expected Results**:
  - Application starts in "draft"
  - Each transition is recorded with timestamp
  - Previous status is maintained in audit log
  - User cannot manually force invalid transitions
  - Status is visible to user at all times

#### TC-IP-034: Draft Application Not Visible to Others Until Submitted
- **Module**: Import
- **Category**: Security
- **Title**: Draft applications only visible to creator until submission
- **Preconditions**:
  - User A creates a draft application
  - Clerk/internal user is logged in
- **Steps**:
  1. Log in as internal user
  2. Search for User A's application in draft status
  3. User A submits the application
  4. Search again
- **Expected Results**:
  - Before submission: Draft does not appear in clerk's queue
  - After submission: Application appears in clerk's queue immediately
  - Version history maintained for audit
  - No security gaps in status visibility

#### TC-IP-035: Approved Application - Cannot Be Edited
- **Module**: Import
- **Category**: Security
- **Title**: Once approved, application cannot be edited
- **Preconditions**:
  - Application has been approved and permit is generated
- **Steps**:
  1. Try to access application edit form
  2. Try to modify item quantity
  3. Try to change exporter
- **Expected Results**:
  - Edit form is disabled/locked
  - All fields display as read-only
  - "Application is approved and locked" message displays
  - Cannot make any modifications
  - Audit entry shows lock timestamp

#### TC-IP-036: Rejected Application - Can Be Resubmitted
- **Module**: Import
- **Category**: Functional
- **Title**: User can fix and resubmit a rejected application
- **Preconditions**:
  - Application was submitted, reviewed, and rejected
  - Rejection reason was recorded: "Missing COO attachment"
- **Steps**:
  1. View rejected application
  2. Click "Edit and Resubmit"
  3. Add missing Certificate of Origin attachment
  4. Click "Resubmit"
  5. Internal user reviews again
- **Expected Results**:
  - Application status changes back to "editable"
  - User can modify content
  - Rejection reason is visible to user
  - Resubmission is recorded separately in audit log
  - New submission timestamp is recorded
  - Previous rejection is retained in history

---

### Section 1.9: Concurrent Operations & Data Integrity

#### TC-IP-037: Two Users Cannot Edit Same Draft Simultaneously
- **Module**: Import
- **Category**: Edge-Case
- **Title**: System handles concurrent edit attempts gracefully
- **Preconditions**:
  - Application ABC is open in edit mode by User A
  - User B logs in and opens same application
- **Steps**:
  1. User A modifies quantity to 100
  2. User A saves changes
  3. User B modifies quantity to 200 simultaneously
  4. User B attempts to save
- **Expected Results**:
  - User B receives warning: "Application was modified by another user"
  - User B can choose: "Reload" or "Overwrite"
  - If reload: User B sees User A's changes
  - If overwrite: User B's changes replace (warning shown)
  - Conflict is logged in audit trail
  - No data corruption occurs

#### TC-IP-038: Application Auto-Save During Edit
- **Module**: Import
- **Category**: Functional
- **Title**: Application data is auto-saved while user is editing
- **Preconditions**:
  - User is editing an application form
  - Auto-save interval is set (e.g., every 30 seconds)
- **Steps**:
  1. Modify quantity field
  2. Wait 30 seconds without saving manually
  3. Refresh page or navigate away
  4. Return to application
- **Expected Results**:
  - Modified quantity is persisted even without clicking Save
  - Auto-save indicator shows: "Last saved: 2 minutes ago"
  - User can see unsaved changes indicator if any
  - No data loss occurs if browser crashes

#### TC-IP-039: Partial Item Entry - Can Resume Later
- **Module**: Import
- **Category**: Functional
- **Title**: User starts adding item, leaves page, and resumes later
- **Preconditions**:
  - User is in the "Add Item" dialog
- **Steps**:
  1. Fill in item details (product, quantity)
  2. Do NOT click Save
  3. Close the modal
  4. Navigate away from application
  5. Return to application after 1 hour
  6. Click "Add Item" again
- **Expected Results**:
  - Item form is fresh/empty (previous partial data cleared)
  - No orphaned item records created
  - Application data is clean
  - OR system remembers partial entry if feature supports it

---

### Section 1.10: Error Handling & Recovery

#### TC-IP-040: Network Error During Submission
- **Module**: Import
- **Category**: Edge-Case
- **Title**: Application handles network failure during submit
- **Preconditions**:
  - Complete application is ready to submit
  - Network connection will be simulated to fail
- **Steps**:
  1. Click "Submit Application"
  2. Network drops mid-submission
  3. Browser shows network/timeout error
  4. User clicks "Retry" or refreshes page
- **Expected Results**:
  - Application status remains "draft" (not submitted)
  - User can retry submission
  - No partial/corrupted record created
  - Error message is user-friendly: "Connection lost. Please check your network and try again."
  - User can verify application is intact before retry

#### TC-IP-041: File Upload Interrupted
- **Module**: Import
- **Category**: Edge-Case
- **Title**: File upload fails mid-transfer
- **Preconditions**:
  - Large file is being uploaded (>2MB)
  - Upload will be interrupted
- **Steps**:
  1. Click "Upload Document"
  2. Select large file
  3. Interrupt upload (disconnect network)
  4. View upload status
- **Expected Results**:
  - Upload stops gracefully
  - Partial file is not saved
  - Error message: "Upload failed - please try again"
  - File does not appear in attachments list
  - User can retry upload

#### TC-IP-042: Database Constraint Violation Handling
- **Module**: Import
- **Category**: Edge-Case
- **Title**: System gracefully handles database errors
- **Preconditions**:
  - Application is being saved
  - Data violates a database constraint (e.g., duplicate UUID)
- **Steps**:
  1. Attempt to submit or save application
  2. Database error occurs (should not happen in normal operation)
- **Expected Results**:
  - User receives generic error: "An error occurred. Please contact support."
  - No database error details leaked to user
  - Error is logged for admin/technical team
  - User's form data is retained (can retry)
  - Application is in a recoverable state

---

## PART 2: INSPECTION MODULE TEST CASES

### Section 2.1: Application Creation & Type Selection

#### TC-INS-001: Create Self-Inspection Application - Happy Path
- **Module**: Inspection
- **Category**: Functional
- **Title**: Importer creates self-inspection certificate application
- **Preconditions**:
  - User is logged in as public user (importer)
  - User is on "Create Inspection Certificate" page
- **Steps**:
  1. Select "Self-Inspection" option
  2. Verify importer details are pre-populated from user profile
  3. Select exporter company from dropdown
  4. Select transport type (Air/Sea/Land)
  5. Select entry point appropriate for transport
  6. Enter ETA (future date)
  7. Click "Save as Draft"
- **Expected Results**:
  - Application is created with type "self"
  - Importer is auto-populated from logged-in user
  - Application status is "draft"
  - Unique UUID is generated
  - Application saved successfully

#### TC-INS-002: Create Company Representative Inspection
- **Module**: Inspection
- **Category**: Functional
- **Title**: Company representative creates inspection on behalf of importer
- **Preconditions**:
  - User is logged in as company representative (internal user)
  - User belongs to an approved inspection company
- **Steps**:
  1. Select "Inspection by Representative" option
  2. Search and select the importer
  3. Enter inspection company representative name
  4. Select transport type
  5. Select entry point
  6. Enter ETA
  7. Click "Save as Draft"
- **Expected Results**:
  - Application created with type "company_representative"
  - Importer is recorded separately from logged-in user
  - Representative details are captured
  - Record shows both importer and representative
  - Status is "draft"

#### TC-INS-003: Switch Between Application Types
- **Module**: Inspection
- **Category**: Functional
- **Title**: User changes inspection type mid-creation
- **Preconditions**:
  - User started creating self-inspection
  - Form is partially filled
- **Steps**:
  1. Have started self-inspection application
  2. Click "Switch to Representative Inspection"
  3. Verify form prompts for company selection
- **Expected Results**:
  - Form type changes to "representative"
  - Some fields retain values where applicable
  - User must select representative/company
  - Can save as draft in new type
  - Previous partial data is cleared/updated appropriately

---

### Section 2.2: Inspection Item Management

#### TC-INS-004: Add Inspection Item (Product to Inspect)
- **Module**: Inspection
- **Category**: Functional
- **Title**: User adds a product to be inspected
- **Preconditions**:
  - Inspection application is in draft with exporter/importer/transport selected
- **Steps**:
  1. Click "Add Item for Inspection"
  2. Select product/consignment item from dropdown
  3. Enter quantity: 50
  4. Select unit (kg/unit/liter)
  5. Enter declared value: 2500.00
  6. Select inspection purpose: "Quality Check"
  7. Enter description: "Standard quality inspection"
  8. Click "Save Item"
- **Expected Results**:
  - Item is added to inspection list
  - All details are displayed
  - Item can be edited or deleted
  - Item remains when application is saved

#### TC-INS-005: Add Multiple Items for Inspection
- **Module**: Inspection
- **Category**: Functional
- **Title**: User adds multiple different products to inspect
- **Preconditions**:
  - Inspection application is open
- **Steps**:
  1. Add first item (Product A, 100 units)
  2. Add second item (Product B, 50 units)
  3. Add third item (Product C, 200 units)
  4. View full item list
  5. Save application
- **Expected Results**:
  - All three items are listed
  - Each item has independent data
  - Total quantity and value calculated correctly
  - All items persist after save
  - Items can be viewed in summary

#### TC-INS-006: Edit Inspection Item Details
- **Module**: Inspection
- **Category**: Functional
- **Title**: User modifies an item in the inspection list
- **Preconditions**:
  - Inspection has at least one item
- **Steps**:
  1. Click "Edit" on an item
  2. Change quantity from 50 to 75
  3. Change value from 2500 to 3750
  4. Change purpose from "Quality Check" to "Certification Audit"
  5. Click "Update"
- **Expected Results**:
  - Item is updated with new values
  - Other items remain unchanged
  - Total inspection value recalculated
  - Changes persist after save

#### TC-INS-007: Remove Item from Inspection
- **Module**: Inspection
- **Category**: Functional
- **Title**: User removes a product from inspection list
- **Preconditions**:
  - Inspection has multiple items
- **Steps**:
  1. Click "Delete" on one item
  2. Confirm deletion
- **Expected Results**:
  - Item is removed
  - Other items remain
  - Total value updates
  - Application status remains "draft"

---

### Section 2.3: Inspection Attachment & Documentation

#### TC-INS-008: Upload Inspection Documentation
- **Module**: Inspection
- **Category**: Functional
- **Title**: User uploads supporting documents for inspection
- **Preconditions**:
  - Inspection application exists with items
  - User has PDF/document files ready
- **Steps**:
  1. Click "Upload Document" for an item
  2. Select file: "Product Certificate.pdf"
  3. Enter document type: "Certificate of Quality"
  4. Click "Upload"
  5. Upload second document: "Lab Test Results.pdf"
- **Expected Results**:
  - Both files are uploaded successfully
  - Files appear in item's attachment list
  - Attachments show filename and upload date
  - Files can be downloaded
  - Files can be deleted individually

#### TC-INS-009: Attach Inspection Plan/Schedule
- **Module**: Inspection
- **Category**: Functional
- **Title**: User attaches the inspection schedule or plan
- **Preconditions**:
  - Multi-item inspection application exists
- **Steps**:
  1. Click "Attach Inspection Plan" for application
  2. Upload file: "Inspection Schedule.pdf"
  3. Select scope: "Complete inspection of all items"
  4. Enter timeline: "2 weeks"
- **Expected Results**:
  - Plan/schedule is attached to application
  - Timeline is recorded
  - Plan is visible on application details
  - Can be downloaded or replaced

#### TC-INS-010: Download All Attachments as ZIP
- **Module**: Inspection
- **Category**: Functional
- **Title**: User downloads all attached documents in one file
- **Preconditions**:
  - Inspection has multiple attachments
- **Steps**:
  1. Click "Download All Documents"
  2. Save ZIP file
  3. Extract and verify contents
- **Expected Results**:
  - ZIP file is created with all attachments
  - File naming preserved
  - Download completes successfully
  - All files intact in ZIP

---

### Section 2.4: Inspection Submission & Workflow

#### TC-INS-011: Submit Self-Inspection Application
- **Module**: Inspection
- **Category**: Functional
- **Title**: Importer submits completed self-inspection for approval
- **Preconditions**:
  - Self-inspection application is in draft
  - All required fields filled
  - At least one item added
  - Attachments uploaded
- **Steps**:
  1. Review application details
  2. Click "Submit for Approval"
  3. Confirm submission
- **Expected Results**:
  - Status changes to "submitted"
  - Submission timestamp recorded
  - Confirmation email sent to importer
  - Application now visible to internal reviewers
  - Importer cannot edit after submission

#### TC-INS-012: Submit Company Representative Inspection
- **Module**: Inspection
- **Category**: Functional
- **Title**: Company representative submits inspection application
- **Preconditions**:
  - Company representative inspection is in draft
  - All details completed
- **Steps**:
  1. Click "Submit for Importer Review"
  2. Review details
  3. Confirm submission
- **Expected Results**:
  - Application submitted to importer for verification
  - Importer receives notification
  - Status: "awaiting importer verification"
  - Representative cannot edit until importer approves

#### TC-INS-013: Importer Verification of Representative Submission
- **Module**: Inspection
- **Category**: Functional
- **Title**: Importer reviews and verifies representative's inspection
- **Preconditions**:
  - Company representative has submitted inspection
  - Importer has received notification
  - Both are different users
- **Steps**:
  1. Importer logs in
  2. Views submitted inspection
  3. Reviews all items and attachments
  4. Clicks "Verify - I approve this inspection"
  5. Importer may add comments: "All details accurate"
- **Expected Results**:
  - Verification recorded with timestamp
  - Importer name/ID recorded
  - Status changes to "verified"
  - Application moves to approval queue
  - Verification cannot be undone without admin

#### TC-INS-014: Importer Rejects Representative Submission
- **Module**: Inspection
- **Category**: Functional
- **Title**: Importer rejects inspection submitted by representative
- **Preconditions**:
  - Representative-submitted inspection awaiting importer verification
- **Steps**:
  1. Importer reviews application
  2. Clicks "Request Changes"
  3. Enters reason: "Quantity stated is incorrect"
  4. Submits rejection
- **Expected Results**:
  - Status changes to "awaiting corrections"
  - Representative receives notification with reason
  - Representative can edit and resubmit
  - History shows rejection reason and date
  - Original submission timestamp preserved

#### TC-INS-015: Withdraw Inspection Application
- **Module**: Inspection
- **Category**: Functional
- **Title**: User withdraws inspection before approval
- **Preconditions**:
  - Inspection is submitted (not yet approved)
- **Steps**:
  1. Click "Withdraw Application"
  2. Enter reason: "Will reschedule inspection"
  3. Confirm withdrawal
- **Expected Results**:
  - Status changes to "withdrawn"
  - Withdrawal recorded with reason and timestamp
  - Internal reviewers no longer see in queue
  - User can resubmit later as new application

---

### Section 2.5: Inspection ETA and Schedule Validation

#### TC-INS-016: ETA Validation - Future Date Required
- **Module**: Inspection
- **Category**: Validation
- **Title**: System rejects inspection with past ETA
- **Preconditions**:
  - Inspection form is open
- **Steps**:
  1. Select ETA: 7 days ago (past date)
  2. Attempt to submit
- **Expected Results**:
  - Submission rejected
  - Error message: "Inspection ETA must be a future date"
  - Application remains in draft
  - Can correct and resubmit

#### TC-INS-017: ETA Consistency with Transport Type
- **Module**: Inspection
- **Category**: Validation
- **Title**: ETA is reasonable given transport type
- **Preconditions**:
  - Transport type: Air (typically faster)
  - Entry point: Airport
- **Steps**:
  1. Select Transport: Air
  2. Set ETA: 30 days from now (unusually far)
  3. Submit inspection
- **Expected Results**:
  - Warning appears: "ETA seems unusually far for air transport"
  - User can override warning
  - OR System enforces max ETA: 2 weeks for Air
  - Business logic determines acceptable range

#### TC-INS-018: Inspection Schedule Conflicts
- **Module**: Inspection
- **Category**: Validation
- **Title**: System prevents scheduling inspection at same entry point simultaneously
- **Preconditions**:
  - Inspection A already scheduled for JKIA on Feb 15, 2026
  - Inspection B being created for JKIA on Feb 15, 2026
- **Steps**:
  1. Create inspection B
  2. Set same ETA and entry point
  3. Attempt to submit
- **Expected Results**:
  - Warning: "Another inspection scheduled for same location/time"
  - Can proceed or select different ETA
  - System tracks all scheduled inspections
  - Supports capacity tracking

---

### Section 2.6: Inspection Status & Approval Workflow

#### TC-INS-019: Inspection Approved - Certificate Generated
- **Module**: Inspection
- **Category**: Functional
- **Title**: Inspection approved by internal user, certificate generated
- **Preconditions**:
  - Inspection submitted and verified
  - Internal reviewer approves
- **Steps**:
  1. Internal user opens inspection
  2. Reviews all items and documentation
  3. Clicks "Approve Inspection"
  4. Enters approval notes: "All items verified"
- **Expected Results**:
  - Status changes to "approved"
  - Inspection certificate is generated (PDF)
  - Certificate contains all details and items
  - Certificate is accessible to importer
  - Timestamp and approver ID recorded

#### TC-INS-020: Inspection Rejected - User Can Resubmit
- **Module**: Inspection
- **Category**: Functional
- **Title**: Inspection rejected by reviewer with reasons
- **Preconditions**:
  - Inspection submitted
- **Steps**:
  1. Internal reviewer clicks "Reject"
  2. Enters reason: "Missing test report for Item A"
  3. Submits rejection
- **Expected Results**:
  - Status changes to "rejected"
  - Reason visible to importer/representative
  - User can click "Edit and Resubmit"
  - Application returns to editable state
  - Can add missing attachments and resubmit

#### TC-INS-021: Inspection Status Visible to Importer
- **Module**: Inspection
- **Category**: Functional
- **Title**: Importer can track inspection status in real-time
- **Preconditions**:
  - Inspection has been submitted
- **Steps**:
  1. Importer logs in
  2. Views inspection application
  3. Checks status: "Under Review"
  4. Internal user approves
  5. Importer refreshes page
- **Expected Results**:
  - Status updates immediately to "Approved"
  - Importer receives notification
  - Certificate becomes available for download
  - Status history shows progression
  - Timeline visible (submitted date → approved date)

#### TC-INS-022: Multiple Inspections Can Be Active
- **Module**: Inspection
- **Category**: Functional
- **Title**: User can have multiple inspections in different states
- **Preconditions**:
  - User has multiple importers or multiple shipments
- **Steps**:
  1. Create inspection A and submit
  2. Create inspection B and save as draft
  3. Create inspection C and submit
  4. View inspection list
- **Expected Results**:
  - All three inspections visible in list
  - Each shows current status (draft, submitted, approved)
  - Can switch between them
  - Each maintains independent data
  - No cross-contamination

---

### Section 2.7: Inspection Permissions & Access

#### TC-INS-023: Importer Sees Only Own Inspections (Self)
- **Module**: Inspection
- **Category**: Security
- **Title**: Self-inspection visible only to creator
- **Preconditions**:
  - User A created self-inspection (UUID: ins-123)
- **Steps**:
  1. User A logs in → Can see inspection
  2. User B logs in → Searches for inspection ins-123
  3. User B tries direct URL access
- **Expected Results**:
  - User A sees own inspection in list
  - User B cannot find User A's inspection
  - Direct URL access denied: "You do not have access"
  - No data leakage

#### TC-INS-024: Representative Sees Client Inspections
- **Module**: Inspection
- **Category**: Security
- **Title**: Company representative sees inspections they created for clients
- **Preconditions**:
  - Company Rep X created inspection for Importer Y
- **Steps**:
  1. Company Rep X logs in
  2. Views "My Inspections" (inspections I created)
  3. Views "Client Inspections" (inspections submitted for my clients)
- **Expected Results**:
  - Rep can see inspection they submitted
  - Rep can see all inspections they've created
  - Rep might NOT edit after client verification
  - Client (Importer Y) can verify and approve

#### TC-INS-025: Internal User (Reviewer) Sees All Submitted Inspections
- **Module**: Inspection
- **Category**: Security
- **Title**: Inspection clerk/reviewer sees all submitted inspections
- **Preconditions**:
  - Multiple users have submitted inspections
  - User is logged in as internal reviewer (clerk)
- **Steps**:
  1. Click "Pending Inspections" or review queue
  2. View list of all submitted inspections
  3. Select any inspection to review
- **Expected Results**:
  - All submitted inspections visible in one queue
  - Can filter by status/date/importer
  - Can open and review any inspection
  - Cannot accidentally see drafts of unsubmitted inspections
  - Audit log records which reviewer accessed what

#### TC-INS-026: Cannot Access Withdrawn Inspection as Reviewer
- **Module**: Inspection
- **Category**: Security
- **Title**: Withdrawn inspections are not in active review queue
- **Preconditions**:
  - Inspection was submitted, then withdrawn by user
- **Steps**:
  1. User withdraws inspection
  2. Look in reviewer's inspection queue
- **Expected Results**:
  - Inspection does not appear in active queue
  - Can be found in archived/withdrawn list if needed
  - No processing occurs for withdrawn inspections

---

### Section 2.8: Inspection Calculation & Data Integrity

#### TC-INS-027: Total Value Calculated from Items
- **Module**: Inspection
- **Category**: Functional
- **Title**: Inspection total value is correctly calculated
- **Preconditions**:
  - Inspection with multiple items
- **Steps**:
  1. Item A: 50 units × $100 = $5,000
  2. Item B: 25 units × $200 = $5,000
  3. Item C: 10 units × $500 = $5,000
  4. View inspection summary
- **Expected Results**:
  - Total displayed: $15,000
  - Calculation is accurate
  - If item removed, total recalculates immediately
  - Formula: SUM(item_quantity × item_unit_price)

#### TC-INS-028: Item Properties Persisted Correctly
- **Module**: Inspection
- **Category**: Functional
- **Title**: All item details are saved and retrieved without data loss
- **Preconditions**:
  - Inspection with items is being saved
- **Steps**:
  1. Add item with special characters in description
  2. Use maximum values: Quantity 999999, Price $9999999.99
  3. Save inspection
  4. Close and reopen application
- **Expected Results**:
  - All data persisted exactly as entered
  - Special characters preserved (if applicable)
  - Large numbers handled correctly
  - No rounding errors
  - Decimal places preserved

#### TC-INS-029: Duplicate Items Properly Handled
- **Module**: Inspection
- **Category**: Edge-Case
- **Title**: User can add same product twice with different quantities
- **Preconditions**:
  - Inspection allows same item in multiple rows
- **Steps**:
  1. Add "Product X" with quantity 100
  2. Add "Product X" again with quantity 200
  3. View item list
  4. Submit inspection
- **Expected Results**:
  - Two separate rows created for same product
  - Each row maintains independent quantity
  - Total shows 300 units of Product X
  - Both rows persist and process separately

---

### Section 2.9: Error Handling & Edge Cases

#### TC-INS-030: Network Failure During Submission
- **Module**: Inspection
- **Category**: Edge-Case
- **Title**: Application handles network loss during inspection submission
- **Preconditions**:
  - Inspection ready to submit
- **Steps**:
  1. Click "Submit"
  2. Simulated network failure occurs
  3. User retries after connection restored
- **Expected Results**:
  - Inspection remains in draft (not partially submitted)
  - Error shown: "Network connection failed"
  - User can retry safely
  - No duplicate submission occurs

#### TC-INS-031: Session Timeout During Item Entry
- **Module**: Inspection
- **Category**: Edge-Case
- **Title**: User session expires while editing inspection
- **Preconditions**:
  - User session timeout is 30 minutes
- **Steps**:
  1. User editing inspection
  2. Leave browser idle for 35 minutes
  3. Try to save or submit
- **Expected Results**:
  - User is redirected to login page
  - Form data is optionally preserved (in sessionStorage/localStorage)
  - After login, can access inspection draft
  - No data loss occurs
  - No duplicate records created

#### TC-INS-032: File Too Large Error
- **Module**: Inspection
- **Category**: Validation
- **Title**: System rejects attachment larger than allowed size
- **Preconditions**:
  - Max file size: 5MB
  - 10MB file available
- **Steps**:
  1. Click "Upload Document"
  2. Select 10MB file
  3. Attempt upload
- **Expected Results**:
  - Upload rejected
  - Error message: "File size exceeds 5MB limit"
  - File not saved
  - User can try smaller file

#### TC-INS-033: Corrupted File in Attachment
- **Module**: Inspection
- **Category**: Edge-Case
- **Title**: System handles corrupted or invalid file upload
- **Preconditions**:
  - File has .pdf extension but is binary/corrupted
- **Steps**:
  1. Select corrupted PDF
  2. Upload file
  3. Later try to download
- **Expected Results**:
  - File upload completes (extensionvalidation)
  - File stored in system
  - Download might fail or display error on open
  - System doesn't crash
  - Graceful error handling

---

## PART 3: CONSIGNMENT MODULE TEST CASES

### Section 3.1: Application Creation & Type Selection

#### TC-CS-001: Create Consignment Certificate - Self Application
- **Module**: Consignment
- **Category**: Functional
- **Title**: Importer creates consignment certificate application (self)
- **Preconditions**:
  - User is logged in as public user
  - At least one exporter exists in system
- **Steps**:
  1. Click "Create Consignment Certificate"
  2. Select "I am applying as importer (self)"
  3. Verify importer pre-populated from user profile
  4. Select exporter company
  5. Select transport type
  6. Select entry point (matches transport)
  7. Enter ETA (future date)
  8. Click "Save as Draft"
- **Expected Results**:
  - Application created with type "self"
  - Application_id UUID generated
  - Status set to "draft"
  - Importer details captured
  - Application saved successfully

#### TC-CS-002: Create Consignment Certificate - Company Representative
- **Module**: Consignment
- **Category**: Functional
- **Title**: Company representative creates consignment on behalf of importer
- **Preconditions**:
  - User is representative of consulting/import company
- **Steps**:
  1. Click "Create Consignment Certificate"
  2. Select "I am a representative applying for an importer"
  3. Search and select importer from system
  4. Enter representative details (name, company, contact)
  5. Select exporter
  6. Select transport type
  7. Select entry point
  8. Enter ETA
  9. Click "Save as Draft"
- **Expected Results**:
  - Application created with type "representative"
  - Importer and representative both recorded separately
  - Status is "draft"
  - Information persisted correctly

#### TC-CS-003: Create Consignment importer Profile During Application
- **Module**: Consignment
- **Category**: Functional
- **Title**: User creates new importer profile inline while creating consignment
- **Preconditions**:
  - User is creating consignment representative application
  - Desired importer not in dropdown list
- **Steps**:
  1. Click "Create New Importer"
  2. Enter importer details: name, phone, address, email
  3. Verify details in database
  4. Application automatically populates new importer
  5. Continue with consignment creation
- **Expected Results**:
  - New importer record created in `consignment_importers` table
  - Importer profile saved and selectable in future
  - Current application links to new importer
  - Can proceed with consignment

---

### Section 3.2: Consignment Permits & Items

#### TC-CS-004: Add Single Consignment Permit Item
- **Module**: Consignment
- **Category**: Functional
- **Title**: User adds one product/permit item to consignment
- **Preconditions**:
  - Consignment application in draft
  - Basic application details filled
- **Steps**:
  1. Click "Add Permit Item"
  2. Select product from conditions list (e.g., "Maize")
  3. Enter quantity: 1000
  4. Select unit: "kilograms"
  5. Enter value: 10000.00
  6. Select purpose: "Commercial Trading"
  7. Click "Save Item"
- **Expected Results**:
  - Item added to permits list
  - Item displays all details
  - Item can be edited or deleted
  - Application can be saved with item
  - Item properties are validated

#### TC-CS-005: Add Multiple Permit Items from Conditions
- **Module**: Consignment
- **Category**: Functional
- **Title**: User adds multiple products with different conditions
- **Preconditions**:
  - Consignment application open
- **Steps**:
  1. Add Item 1: "Maize" - 1000 kg
  2. Add Item 2: "Rice" - 500 kg
  3. Add Item 3: "Wheat" - 750 kg
  4. View complete permits list
  5. Save application
- **Expected Results**:
  - All three items listed independently
  - Each item retains its own data
  - Total value calculated: Sum of all items
  - All items persist after save
  - Can be submitted as multi-item consignment

#### TC-CS-006: Edit Consignment Permit Item
- **Module**: Consignment
- **Category**: Functional
- **Title**: User modifies a permit item already added
- **Preconditions**:
  - Consignment has at least one permit item
- **Steps**:
  1. Click "Edit" on permit item
  2. Change quantity from 1000 to 1500
  3. Update value accordingly
  4. Click "Update Item"
- **Expected Results**:
  - Item quantity updated
  - Value recalculated
  - Other items unchanged
  - Changes persist
  - No duplicate created

#### TC-CS-007: Delete Permit Item
- **Module**: Consignment
- **Category**: Functional
- **Title**: User removes a permit item from consignment
- **Preconditions**:
  - Consignment has 2+ permit items
- **Steps**:
  1. Click "Delete" on one item
  2. Confirm deletion
- **Expected Results**:
  - Item removed from list
  - Other items remain
  - Total value recalculates
  - Application remains in draft
  - No orphan records

#### TC-CS-008: Reuse Recently Deleted Item
- **Module**: Consignment
- **Category**: Edge-Case
- **Title**: User deletes then re-adds the same item with new quantities
- **Preconditions**:
  - Application has a permit item
- **Steps**:
  1. Delete "Maize" item (1000 kg)
  2. Add "Maize" again with 2000 kg
  3. Verify both are different rows
- **Expected Results**:
  - New Maize entry is independent
  - Previous quantity not auto-filled
  - Can have multiple rows of same item if needed
  - Data integrity maintained

---

### Section 3.3: Consignment Attachments & Documentation

#### TC-CS-009: Upload Attachment for Permit Item
- **Module**: Consignment
- **Category**: Functional
- **Title**: User uploads supporting document for a permit item
- **Preconditions**:
  - Consignment has permit item
  - Document file available
- **Steps**:
  1. Click "Upload Document" on permit item
  2. Select file: "Certificate_of_Origin.pdf"
  3. Enter document description: "COO from exporter"
  4. Click "Upload"
- **Expected Results**:
  - File uploaded successfully
  - File appears in item's attachments
  - Can download file
  - Can delete file
  - Metadata (upload date, name) preserved

#### TC-CS-010: Upload Multiple Attachments Per Item
- **Module**: Consignment
- **Category**: Functional
- **Title**: Item has multiple supporting documents
- **Preconditions**:
  - Permit item created
- **Steps**:
  1. Upload "COO.pdf"
  2. Upload "Invoice.pdf"
  3. Upload "Packing List.pdf"
  4. View all attachments for item
- **Expected Results**:
  - All three files listed
  - Each file downloadable independently
  - File sizes shown
  - Upload timestamps accurate
  - All persist after save

#### TC-CS-011: Attachment Required Validation
- **Module**: Consignment
- **Category**: Validation
- **Title**: System enforces attachment requirement before submission (if applicable)
- **Preconditions**:
  - Item condition requires "Certificate of Origin"
  - Item has no COO attached
- **Steps**:
  1. Try to submit consignment
- **Expected Results**:
  - Submission blocked
  - Error: "Item 'Maize' missing required 'Certificate of Origin'"
  - Can add attachment and resubmit

---

### Section 3.4: Consignment Conditions & Restrictions

#### TC-CS-012: Item Subject to Country Restriction
- **Module**: Consignment
- **Category**: Validation
- **Title**: System enforces country-based import restrictions
- **Preconditions**:
  - Item "Medication" cannot come from "Pakistan"
  - User selecting Pakistani exporter
- **Steps**:
  1. Select exporter: Pakistan Company X
  2. Add item: "Medication"
  3. Attempt to submit
- **Expected Results**:
  - Warning or error: "Medication cannot be imported from Pakistan"
  - Submission blocked
  - Must select different exporter or item

#### TC-CS-013: Item Quantity Limit Validation
- **Module**: Consignment
- **Category**: Validation
- **Title**: Item has maximum quantity restriction
- **Preconditions**:
  - Item "Honey" max quantity: 5000 kg
  - User enters 10000 kg
- **Steps**:
  1. Select "Honey"
  2. Enter quantity: 10000 kg
  3. Try to submit
- **Expected Results**:
  - Validation fails
  - Error: "Quantity for Honey cannot exceed 5000 kg"
  - User must reduce quantity to 5000 or less

#### TC-CS-014: Item Purpose Restriction
- **Module**: Consignment
- **Category**: Validation
- **Title**: Item restricted to specific purpose
- **Preconditions**:
  - Item "Pharmaceutical" allowed only for: Medical Use, Research
  - Not for: Commercial Trade
- **Steps**:
  1. Add "Pharmaceutical" item
  2. Select purpose: "Commercial Trade"
  3. Click "Save Item"
- **Expected Results**:
  - Error or warning: "Pharmaceutical can only be imported for Medical Use or Research"
  - Item not added, or requires override
  - Can select valid purpose instead

#### TC-CS-015: Multiple Conditions on Same Item
- **Module**: Consignment
- **Category**: Validation
- **Title**: Item with multiple restrictions must satisfy all
- **Preconditions**:
  - Item has:
    - Max 1000 units
    - Only from approved countries: Kenya, Tanzania, Uganda
    - Medical purpose only
- **Steps**:
  1. Select exporter: Pakistan
  2. Add item with 500 units
  3. Set purpose: "Commercial"
  4. Submit
- **Expected Results**:
  - Multiple validation errors shown
  - Lists all violations: country, purpose
  - Cannot submit until ALL conditions met

#### TC-CS-016: Condition Category lookup
- **Module**: Consignment
- **Category**: Functional
- **Title**: Permit items loaded from conditions table correctly
- **Preconditions**:
  - Conditions table populated with items
- **Steps**:
  1. Open "Add Permit Item" dialog
  2. Click product dropdown
  3. Verify all items from conditions are available
  4. Select one
- **Expected Results**:
  - All items from `consignment_conditions` table appear
  - Items include their conditions (quantity, countries, purposes)
  - Can search/filter items
  - Correct item selected when clicked

---

### Section 3.5: Consignment Submission & Workflow

#### TC-CS-017: Submit Consignment Application - Happy Path
- **Module**: Consignment
- **Category**: Functional
- **Title**: User submits complete consignment certificate application
- **Preconditions**:
  - Application in draft with:
    - Importer and exporter selected
    - Transport and entry point selected
    - 1+ permit items with valid conditions
    - Attachments uploaded
- **Steps**:
  1. Review application details
  2. Review all permit items
  3. Click "Submit Application"
  4. Confirm in dialog
- **Expected Results**:
  - Status changes to "submitted"
  - Submission timestamp recorded
  - User receives confirmation email
  - Application visible to internal reviewers
  - Application locked (no user edits)
  - UUID/reference number provided to user

#### TC-CS-018: Submit Application - Validation Errors Prevent
- **Module**: Consignment
- **Category**: Validation
- **Title**: Incomplete application cannot be submitted
- **Preconditions**:
  - Application missing entry point
- **Steps**:
  1. Click "Submit"
- **Expected Results**:
  - Submission blocked
  - Error message: "Entry point is required"
  - Application remains in draft
  - User can complete and retry

#### TC-CS-019: Consignment Approved - Permits Generated
- **Module**: Consignment
- **Category**: Functional
- **Title**: Internal user approves consignment, permits generated
- **Preconditions**:
  - Consignment submitted
  - Internal reviewer reviews
- **Steps**:
  1. Internal user opens consignment
  2. Reviews all items and conditions
  3. Clicks "Approve"
  4. Enters approval notes
  5. Click "Generate Permits"
- **Expected Results**:
  - Status changes to "approved"
  - Permit documents generated (one per item or one combined)
  - Permits include:
    - Consignment details
    - Item details with quantity/value
    - Importer/exporter info
    - Entry point and ETA
    - Approval signature/date
  - Permits available for download
  - Email notification sent to importer

#### TC-CS-020: Consignment Rejected - User Can Reapply
- **Module**: Consignment
- **Category**: Functional
- **Title**: Rejected consignment can be corrected and resubmitted
- **Preconditions**:
  - Consignment rejected with reason: "Missing invoice for Item A"
- **Steps**:
  1. Importer receives rejection notification
  2. Opens consignment application
  3. Clicks "Edit and Reapply"
  4. Adds missing invoice
  5. Resubmits
- **Expected Results**:
  - Application returns to editable state
  - Rejection reason visible
  - Can make changes
  - Resubmission is recorded separately
  - Previous rejection retained in history
  - Previous submission attempt preserved

#### TC-CS-021: Consignment Status Transitions
- **Module**: Consignment
- **Category**: Functional
- **Title**: Application follows correct status progression
- **Preconditions**:
  - New consignment created
- **Steps**:
  1. Create consignment → Status: "draft"
  2. Submit → Status: "submitted"
  3. Reviewer assigns → Status: "under review"
  4. Reviewer approves → Status: "approved"
  5. Permits generated → Status: "permits generated"
  6. All permits expire → Status: "expired"
- **Expected Results**:
  - Each transition recorded with timestamp
  - Status cannot go backward (except to "editable" on rejection)
  - All users see current status
  - Previous status retained in audit log
  - Cannot manually skip status steps

#### TC-CS-022: Duplicate Consignment Prevention
- **Module**: Consignment
- **Category**: Validation
- **Title**: System detects and prevents duplicate applications for same shipment
- **Preconditions**:
  - Consignment A submitted: Exporter X, 1000 kg Maize, ETA Feb 15
  - User creates Consignment B with identical details
- **Steps**:
  1. Create Consignment B with same exporter, item, qty, ETA
  2. Try to submit
- **Expected Results**:
  - Warning: "Similar application already exists for this shipment"
  - Can proceed or view existing
  - Both can exist if truly different purposes
  - System tracks by: exporter + item + qty + approx date/entry point

---

### Section 3.6: Consignment Importer Management

#### TC-CS-023: Create New Consignment Importer
- **Module**: Consignment
- **Category**: Functional
- **Title**: User creates and stores new importer profile for future use
- **Preconditions**:
  - User is in consignment application
  - New importer not in existing list
- **Steps**:
  1. Click "Add New Importer"
  2. Enter details:
     - Name: "ABC Trading Company"
     - License/ID: "IMPORT-12345"
     - Contact: "+ 254 123456789"
     - Address: "Nairobi, Kenya"
     - Email: "info@abctrading.com"
  3. Click "Save Importer"
  4. Importer auto-selected in current application
- **Expected Results**:
  - Importer record created in `consignment_importers` table
  - Importer immediately available in dropdown
  - Current application uses new importer
  - Importer can be reused in future applications

#### TC-CS-024: Edit Consignment Importer Profile
- **Module**: Consignment
- **Category**: Functional
- **Title**: User updates existing importer details
- **Preconditions**:
  - Importer profile exists
  - User is selecting importer for new consignment
- **Steps**:
  1. Select importer from dropdown
  2. Click "Edit Importer" next to selection
  3. Update phone number
  4. Update address
  5. Click "Save Changes"
- **Expected Results**:
  - Importer record updated
  - Changes reflected immediately
  - New applications use updated info
  - Previous applications unaffected (historical data preserved)
  - Multiple users can see updated profile

#### TC-CS-025: List Consignment Importers
- **Module**: Consignment
- **Category**: Functional
- **Title**: User views all saved importers
- **Preconditions**:
  - Multiple importers created
- **Steps**:
  1. Click "View Importers"
  2. See list with all importers
  3. Search for specific importer
- **Expected Results**:
  - List shows all importers created by user (or all in system if admin)
  - Can filter/search by name, license
  - Can edit or delete from list
  - Quick access to importer details

#### TC-CS-026: Importers Shared - Visibility Rules
- **Module**: Consignment
- **Category**: Security
- **Title**: Importers created by one user visible to other representatives of same company
- **Preconditions**:
  - Company X has 2 representatives: Rep A and Rep B
  - Rep A created "Importer ABC"
- **Steps**:
  1. Rep A logs in → Can see "Importer ABC"
  2. Rep B logs in → Can see "Importer ABC"
  3. User C (different company) logs in → Cannot see "Importer ABC"
- **Expected Results**:
  - Importers scoped to company/representative team
  - Not globally visible
  - privacy maintained between different organizations

---

### Section 3.7: Permit Regeneration & Reapplication

#### TC-CS-027: Regenerate Expired Permit
- **Module**: Consignment
- **Category**: Functional
- **Title**: User can regenerate permit after original expires
- **Preconditions**:
  - Original permit has expired (ETA + 30 days passed)
  - Application can be reviewed and resubmitted
- **Steps**:
  1. Click "Regenerate Permit" on expired consignment
  2. Review current application details (unchanged)
  3. Click "Reapply for New Permit"
  4. Provide reason: "Original permit expired, need extension"
- **Expected Results**:
  - New application_id created OR new permit generated from same app
  - New permit with new dates issued
  - Old permit still visible in history
  - New permit linked to original application
  - Importer notified of new permit

#### TC-CS-028: Modify Application and Reapply
- **Module**: Consignment
- **Category**: Functional
- **Title**: User modifies rejected consignment and reapplies
- **Preconditions**:
  - Consignment was rejected
  - User has made corrections
- **Steps**:
  1. Open rejected application
  2. Modify quantity from 500 to 300 kg
  3. Replace rejected batch of attachments with corrected docs
  4. Click "Reapply for Permit"
  5. Confirm that changes made
- **Expected Results**:
  - New version of application created (or versioning in database)
  - Previous version retained for audit
  - New submission timestamp recorded
  - Resubmission tracked as separate event
  - System notes: "Reapplication attempt #2"
  - Cannot be mistaken for original submission

#### TC-CS-029: Multiple Consecutive Reapplications
- **Module**: Consignment
- **Category**: Edge-Case
- **Title**: User reapplies multiple times after rejections
- **Preconditions**:
  - Consignment rejected twice
- **Steps**:
  1. First submission + rejection
  2. Modify and reapply (Attempt #2)
  3. Second rejection
  4. Modify and reapply (Attempt #3)
  5. Approval
- **Expected Results**:
  - All attempts tracked separately
  - Final approval shows attempt #3
  - All rejections and reasons visible
  - Complete history accessible
  - No data loss or confusion

#### TC-CS-030: Cancel Reapplication in Progress
- **Module**: Consignment
- **Category**: Functional
- **Title**: User can cancel an ongoing reapplication attempt
- **Preconditions**:
  - User started to modify rejected application
- **Steps**:
  1. Open rejected consignment in edit mode
  2. Make some changes
  3. Click "Cancel Modifications"
  4. Confirm cancellation
- **Expected Results**:
  - Changes discarded
  - Application returns to "rejected" state
  - Can attempt reapply later
  - No partial/corrupted record created

---

### Section 3.8: Permissions & Access Control

#### TC-CS-031: User Can Only See Own Consignments
- **Module**: Consignment
- **Category**: Security
- **Title**: User A cannot view consignments created by User B
- **Preconditions**:
  - User A and User B both have consignments
  - Consignment X (UUID: cs-x-123) created by User B
- **Steps**:
  1. Log out as User A
  2. Try to access: /public/view_consignment_certificate/cs-x-123
  3. Try to edit User B's draft
- **Expected Results**:
  - Access denied
  - Redirect to own consignments or 403 error
  - No consignment data revealed
  - Security maintained

#### TC-CS-032: Representative Can Access Client Consignments
- **Module**: Consignment
- **Category**: Security
- **Title**: Company representative can view/manage consignments created for their clients
- **Preconditions**:
  - Representative X created consignment for Client Y
- **Steps**:
  1. Rep X logs in
  2. Views "My Applications" (created by Rep X)
  3. Views "Client Applications" (submitted on behalf of clients)
  4. Can access consignment for Client Y
- **Expected Results**:
  - Rep can see own consignments
  - Rep can see consignments they created for clients
  - Rep can view but maybe not edit once submitted (depends on business logic)
  - Client Y can also see and verify

#### TC-CS-033: Internal Reviewer Sees All Submitted Consignments
- **Module**: Consignment
- **Category**: Security
- **Title**: Internal clerk can access all consignments in approval queue
- **Preconditions**:
  - Multiple users submitted consignments
  - User is internal reviewer (clerk)
- **Steps**:
  1. Click "Review Consignments"
  2. View queue of all submitted applications
  3. Open any consignment for review
- **Expected Results**:
  - All submitted consignments visible in queue
  - Can filter/sort by date/importer/status
  - Can assign to self or another reviewer
  - Cannot accidentally see drafts of other users

#### TC-CS-034: Approved Consignment - Read Only for Importer
- **Module**: Consignment
- **Category**: Security
- **Title**: Once approved, importer can view but not edit permit
- **Preconditions**:
  - Consignment approved and permit generated
  - Importer logs in
- **Steps**:
  1. Open approved consignment
  2. Try to click "Edit" button
  3. Try to modify any field
- **Expected Results**:
  - Edit button disabled or not visible
  - Fields displayed as read-only
  - Message: "This permit is approved and locked"
  - Cannot make changes
  - Can download/print permit

---

### Section 3.9: Multi-Item Consignment & Calculations

#### TC-CS-035: Multi-Item Consignment - Total Value Calculation
- **Module**: Consignment
- **Category**: Functional
- **Title**: System correctly calculates total value across multiple items
- **Preconditions**:
  - Consignment with 3 items
- **Steps**:
  1. Item 1: 100 kg Maize @ $10/kg = $1,000
  2. Item 2: 50 kg Rice @ $20/kg = $1,000
  3. Item 3: 75 kg Wheat @ $15/kg = $1,125
  4. View consignment summary
- **Expected Results**:
  - Displayed total: $3,125
  - Calculation accurate
  - Updated if any item modified
  - No rounding errors
  - Formula: SUM(quantity × unit_price) for all items

#### TC-CS-036: Item Order Maintained
- **Module**: Consignment
- **Category**: Functional
- **Title**: Permit items maintain insertion order
- **Preconditions**:
  - Consignment with multiple items added in specific order
- **Steps**:
  1. Add Item A, then B, then C
  2. Save consignment
  3. Close and reopen
  4. View item list
- **Expected Results**:
  - Items appear in order added: A, B, C
  - Order preserved across saves
  - No random reordering
  - Item #1, #2, #3 clearly identifiable

#### TC-CS-037: Item Quantity and Unit Combinations
- **Module**: Consignment
- **Category**: Functional
- **Title**: Different items can use different measurement units
- **Preconditions**:
  - Adding items with various units
- **Steps**:
  1. Item 1: "Wheat" - 1000 kilograms
  2. Item 2: "Oil" - 500 liters
  3. Item 3: "Cloth" - 10000 pieces
  4. View consignment
- **Expected Results**:
  - Each item displays own unit correctly
  - Can convert/compare if needed (optional)
  - No unit conversion errors
  - Summary shows: "1000 kg, 500 L, 10000 pieces"
  - Values calculated per item

#### TC-CS-038: Zero or Negative Values Rejected
- **Module**: Consignment
- **Category**: Validation
- **Title**: System rejects invalid quantities/prices
- **Preconditions**:
  - Adding permit item
- **Steps**:
  1. Try to enter quantity: 0
  2. Try to enter price: -100
  3. Try to enter quantity: -50
- **Expected Results**:
  - All rejected with error
  - Message: "Quantity must be greater than 0"
  - Message: "Price cannot be negative"
  - Item not added until valid values provided

---

### Section 3.10: Error Handling & Edge Cases

#### TC-CS-039: Network Failure During Consignment Submission
- **Module**: Consignment
- **Category**: Edge-Case
- **Title**: Network loss during submission is handled gracefully
- **Preconditions**:
  - Ready to submit consignment
- **Steps**:
  1. Click "Submit"
  2. Simulate network failure
  3. Verify failure message
  4. Restore network and retry
- **Expected Results**:
  - Consignment NOT partially submitted
  - Remains in draft state
  - User can safely retry after network restored
  - No duplicate submission occurs
  - Error message: "Network error. Please try again."

#### TC-CS-040: File Size Limits on Attachments
- **Module**: Consignment
- **Category**: Validation
- **Title**: Large attachments are rejected
- **Preconditions**:
  - File size limit: 5MB
  - 15MB file available
- **Steps**:
  1. Try to upload 15MB file
  2. Observe rejection
- **Expected Results**:
  - Upload rejected
  - Error: "File size exceeds 5MB limit"
  - File not saved
  - User can compress and retry

#### TC-CS-041: Invalid File Type Upload
- **Module**: Consignment
- **Category**: Validation
- **Title**: System rejects unsupported file format
- **Preconditions**:
  - Allowed types: PDF, DOC, DOCX, JPG, PNG
  - .exe or .bat file available
- **Steps**:
  1. Try to upload .exe file
- **Expected Results**:
  - Upload rejected
  - Error: "File type not allowed. Accepted: PDF, DOC, DOCX, JPG, PNG"
  - No security risk
  - Can upload valid file

#### TC-CS-042: Session Timeout During Multi-Step Process
- **Module**: Consignment
- **Category**: Edge-Case
- **Title**: User session expires while creating consignment with multiple items
- **Preconditions**:
  - User in middle of adding items
  - Session timeout: 30 minutes
  - User idle for 35 minutes
- **Steps**:
  1. User adding Item 3 of 5 items
  2. Session expires
  3. Try to save item
- **Expected Results**:
  - Redirected to login
  - Consignment draft is preserved
  - After re-login, can access draft
  - Items 1-2 are saved; Item 3 entry is lost (not yet saved)
  - Can resume adding Item 3

#### TC-CS-043: Concurrent Edit - Conflict Resolution
- **Module**: Consignment
- **Category**: Edge-Case
- **Title**: Two users try to edit same consignment draft
- **Preconditions**:
  - User A and User B both opening same draft (shouldn't normally happen, but handling concurrency)
- **Steps**:
  1. User A modifies item quantity to 100
  2. User B modifies item quantity to 200 (simultaneously)
  3. User A saves first
  4. User B attempts to save
- **Expected Results**:
  - User B receives conflict notification
  - Options: "Reload" (take User A's version) or "Overwrite" (use User B's version)
  - If reload: User B sees User A's changes (100)
  - If overwrite: User B's changes saved (200)
  - Conflict logged in audit
  - No data corruption

---

## PART 4: CROSS-CUTTING TEST CASES & SHARED SCENARIOS

### Section 4.1: Common Permission Patterns

#### TC-CROSS-001: Public User Role Visibility
- **Module**: Import, Inspection, Consignment
- **Category**: Security
- **Title**: Public users (importers) can only manage own applications
- **Expected Behaviors**:
  - Cannot see applications of other importers
  - Can see all own applications (all statuses)
  - Cannot access any application via direct URL tampering
  - Draft applications completely hidden from others
  - Submitted applications visible only in status feedback, not editable

#### TC-CROSS-002: Company Representative Visibility
- **Module**: Import, Inspection, Consignment
- **Category**: Security
- **Title**: Company representatives see own and client applications
- **Expected Behaviors**:
  - Can create applications on behalf of multiple clients
  - Can see all their own applications
  - Can see applications created for their clients
  - Cannot edit after client verification/submission (in some workflows)
  - Cannot access other company representatives' applications

#### TC-CROSS-003: Internal Clerk Visibility & Permissions
- **Module**: Import, Inspection, Consignment
- **Category**: Security
- **Title**: Internal users (clerks) can review all submitted applications
- **Expected Behaviors**:
  - See all submitted applications in review queue
  - Cannot see draft applications from other users
  - Can approve, reject, request changes
  - Can reassign applications to other clerks
  - Can view applicant details and history
  - Cannot delete applications (audit trail preserved)

#### TC-CROSS-004: Admin User Full Access
- **Module**: Import, Inspection, Consignment
- **Category**: Security
- **Title**: Administrator can access and manage all applications
- **Expected Behaviors**:
  - Can view any application regardless of status
  - Can modify or delete (with audit trail)
  - Can reassign applications
  - Can override rejections/approvals
  - Can access all audit logs
  - Can view performance metrics and reports

---

### Section 4.2: Status Consistency & Metadata

#### TC-CROSS-005: Last Modified Tracking
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: System tracks last modification timestamp and user
- **Expected Behaviors**:
  - Each save updates `updated_at` timestamp
  - `updated_by` records which user made changes
  - Draft auto-saves also update metadata
  - Timestamps accurate to seconds
  - Cannot manually change timestamps
  - Visible in audit log

#### TC-CROSS-006: Status Change Audit Trail
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: Every status change is recorded with timestamp and reason
- **Expected Behaviors**:
  - Status changes recorded in audit table
  - Timestamp of each transition
  - User/role who made change
  - Reason/notes for the change
  - Previous and new status both logged
  - Cannot be modified after recording

#### TC-CROSS-007: Application UUID Uniqueness
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: Each application has unique identifier
- **Expected Behaviors**:
  - UUID generated on creation (UUID v4 or similar)
  - UUID never changes during application lifetime
  - UUID is globally unique across all modules
  - UUID used for URL access and database lookups
  - Cannot be manually set by user

---

### Section 4.3: Email Notifications

#### TC-CROSS-008: Submission Confirmation Email
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: User receives email confirmation of submission
- **Expected Behaviors**:
  - Email sent immediately upon submission
  - Email contains:
    - Application reference number (UUID)
    - Application type (Import/Inspection/Consignment)
    - Summary of submitted details
    - Estimated review timeframe
    - Link to track status
  - Email address from user profile
  - Email template localized (if applicable)

#### TC-CROSS-009: Status Update Notification
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: User notified when application status changes
- **Expected Behaviors**:
  - Email sent on: Approval, Rejection, Request for Changes
  - Email includes specific reason/notes
  - Links to view updated application
  - Immediate notification (no delays)
  - Can be configured via user preferences (optional)

#### TC-CROSS-010: Approval/Permit Ready Notification
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: User notified when permit is ready for download
- **Expected Behaviors**:
  - Email sent upon permit generation
  - Email contains:
    - Permit reference number
    - Permit document as attachment or download link
    - Validity period/expiration date
    - Next steps (payment, collection, etc.)

#### TC-CROSS-011: Rejection Notification with Details
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: User receives detailed rejection reason
- **Expected Behaviors**:
  - Email explains why submission rejected
  - Lists specific missing items or errors
  - Guides user on what needs correction
  - Links to edit and resubmit
  - Includes contact info for support if needed

---

### Section 4.4: Data Validation - Shared Rules

#### TC-CROSS-012: Required Field Validation
- **Module**: Import, Inspection, Consignment
- **Category**: Validation
- **Title**: All required fields must be filled before submission
- **Required Fields** (per module):
  - **All**: Importer, Exporter, Transport Type, Entry Point, ETA
  - **Import**: At least 1 consignment item
  - **Inspection**: At least 1 item to inspect, inspection purpose
  - **Consignment**: At least 1 permit item
- **Expected Behaviors**:
  - Form prevents submission with empty required fields
  - Error messages identify which fields are required
  - Fields marked with asterisk (*) in UI
  - Cannot bypass via direct API calls

#### TC-CROSS-013: Email Format Validation
- **Module**: Import, Inspection, Consignment
- **Category**: Validation
- **Title**: Email addresses are validated
- **Expected Behaviors**:
  - Must contain @ and domain
  - Invalid emails rejected: "notanemail", "@domain.com", "user@"
  - Valid emails accepted: "user@domain.com", "first.last@co.uk"
  - Server-side validation (not just client-side)
  - Email trimmed of whitespace

#### TC-CROSS-014: Phone Number Validation (if applicable)
- **Module**: Import, Inspection, Consignment
- **Category**: Validation
- **Title**: Phone numbers follow format rules
- **Expected Behaviors**:
  - Must be 10+ digits or E.164 format
  - Allow + prefix, spaces, dashes as formatting
  - Strip formatting and validate core digits
  - Country code optional if system default known
  - Invalid: "12345", "abcdefgh"

#### TC-CROSS-015: Date/ETA Validation
- **Module**: Import, Inspection, Consignment
- **Category**: Validation
- **Title**: Dates must be valid and in correct range
- **Expected Behaviors**:
  - ETA must be future date (not today, not past)
  - ETA cannot be more than X days in advance (e.g., 365 days)
  - Date format must match system locale
  - Invalid dates rejected: "32/13/2026", "2026-13-32"
  - Leap year dates handled correctly

#### TC-CROSS-016: Address Fields - Special Character Handling
- **Module**: Import, Inspection, Consignment
- **Category**: Validation
- **Title**: Address fields handle international characters and punctuation
- **Expected Behaviors**:
  - Accept letters, numbers, spaces, common punctuation
  - Accept accented characters: "Montréal", "São Paulo", "Åre"
  - Accept Arabic/Chinese if applicable: "القاهرة", "北京"
  - Reject HTML/scripts (XSS prevention): "<script>", "<img>"
  - Store and retrieve without data loss

---

### Section 4.5: Performance & Load Testing (Informational)

#### TC-CROSS-017: Form Submission Performance
- **Module**: Import, Inspection, Consignment
- **Category**: Functional (Performance)
- **Title**: Application submission completes in acceptable time
- **Expected Behaviors**:
  - Submission of 10+ item application completes in < 3 seconds
  - No timeout on normal network (> 1 Mbps)
  - No timeout with 2+ MB attachment
  - UI responsive during submission (loading indicator shown)
  - Can be cancelled during long submission (optional)

#### TC-CROSS-018: Attachment Upload Performance
- **Module**: Import, Inspection, Consignment
- **Category**: Functional (Performance)
- **Title**: File uploads handle various sizes and speeds
- **Expected Behaviors**:
  - 5MB file uploads in < 30 seconds on 4G
  - 1MB file uploads in < 10 seconds
  - Progress bar shows upload progress
  - Can pause/resume large uploads (if feature exists)
  - Timeout gracefully if > 5 min (display error)

#### TC-CROSS-019: List Loading Performance
- **Module**: Import, Inspection, Consignment
- **Category**: Functional (Performance)
- **Title**: Application list pages load quickly
- **Expected Behaviors**:
  - 100 applications load in < 2 seconds
  - 1000 applications with pagination load in < 2 seconds per page
  - Filtering/sorting doesn't require full page reload
  - Lazy loading of attachments (don't load all files for each item)
  - Database queries optimized (no N+1 problems)

---

### Section 4.6: Data Export & Reporting (Informational)

#### TC-CROSS-020: Export Application to PDF
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: User can export application as PDF
- **Expected Behaviors**:
  - "Export to PDF" button available on application details
  - PDF includes all application data and items
  - PDF is printable and properly formatted
  - PDF file named with application ID and date
  - No user data left unsecured in file

#### TC-CROSS-021: Batch Export (Admin)
- **Module**: Import, Inspection, Consignment
- **Category**: Functional
- **Title**: Admin can export multiple applications
- **Expected Behaviors**:
  - Can select date range and filters
  - Export as CSV or Excel
  - CSV includes all relevant columns and data
  - Large exports completed via background job
  - Download link provided when ready

---

## SUMMARY OF TEST CASES

### By Module:
- **Import Module**: 42 test cases (TC-IP-001 to TC-IP-042)
- **Inspection Module**: 33 test cases (TC-INS-001 to TC-INS-033)
- **Consignment Module**: 43 test cases (TC-CS-001 to TC-CS-043)
- **Cross-Cutting**: 21 test cases (TC-CROSS-001 to TC-CROSS-021)
- **Total**: 139 test cases

### By Category:
- **Functional**: ~95 test cases
- **Validation**: ~25 test cases
- **Security**: ~15 test cases
- **Edge-Case**: ~4 test cases

### Coverage Areas:
1. ✅ Application Creation & Draft Management
2. ✅ Item/Permit Management
3. ✅ Document Upload & Attachment
4. ✅ Submission & Workflow
5. ✅ Status Tracking
6. ✅ Approval/Rejection Handling
7. ✅ Permission & Access Control
8. ✅ Data Validation
9. ✅ Error Handling
10. ✅ Concurrent Operations
11. ✅ Email Notifications
12. ✅ Performance Considerations
13. ✅ Cross-module Consistency

---

## TEST EXECUTION GUIDELINES

### Recommended Execution Order:
1. **Smoke Tests** (Quick validation of core functionality)
   - TC-IP-001, TC-INS-001, TC-CS-001 (Create application)
   - TC-IP-016, TC-INS-011, TC-CS-017 (Submit application)

2. **Functional Tests** (Complete workflows)
   - All "Happy Path" and "Functional" category tests
   - Test each module independently first
   - Then test cross-module scenarios

3. **Validation & Security Tests**
   - All "Validation" and "Security" category tests
   - Test permission boundaries
   - Test data integrity

4. **Edge Cases & Error Handling**
   - All "Edge-Case" tests
   - Network failure scenarios
   - Performance tests (optional)

### Test Environment Setup:
- Fresh database with seed data
- Test user accounts (admin, clerk, public users, representatives)
- Sample exporters, importers, entry points
- Sample product conditions/restrictions
- Mock email service (optional but helpful)

### Expected Outcomes:
- 100% pass rate for all "Functional" tests
- 100% pass rate for all "Security" tests
- 100% pass rate for all "Validation" tests
- Document any failures with: Test ID, Steps, Expected vs Actual, Screenshots

