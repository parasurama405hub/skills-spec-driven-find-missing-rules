## ADDED Requirements

### Requirement: Partner's file layout
Source: retro/gap-comparison.md, gap 2.

The plan MUST specify the partner's file layout.

#### Scenario: Plan specifies partner file layout
- **GIVEN** a plan for the vision rider
- **WHEN** the plan is completed
- **THEN** it specifies the partner's file layout

### Requirement: Setup lead time
Source: Product owner's answer 4.

A vision rider MUST take effect on the first day of a month at least 30
calendar days after its configuration is approved. A shorter start MUST be
approved by both the product owner and underwriting.

#### Scenario: Standard lead time
- **GIVEN** a vision rider configuration has been approved
- **WHEN** its effective date is set
- **THEN** the effective date is the first day of a month at least 30 calendar days after approval

#### Scenario: Shorter start without both approvals
- **GIVEN** the requested effective date is less than 30 calendar days after configuration approval
- **WHEN** both the product owner and underwriting have not approved the shorter start
- **THEN** the shorter start MUST NOT be used

#### Scenario: Shorter start with both approvals
- **GIVEN** the requested effective date is less than 30 calendar days after configuration approval
- **WHEN** both the product owner and underwriting approve the shorter start
- **THEN** the shorter start is approved

### Requirement: Independent configuration approval
Source: Product owner's answer 1.

A vision rider configuration MUST be reviewed and approved by a second
configuration analyst who did not build it.

#### Scenario: Configuration receives independent approval
- **GIVEN** a configuration analyst has built the rider configuration
- **WHEN** another configuration analyst reviews and approves it
- **THEN** the configuration has been reviewed and approved by someone other than its builder

#### Scenario: Builder attempts to approve their configuration
- **GIVEN** a configuration analyst has built the rider configuration
- **WHEN** that same analyst attempts to approve it
- **THEN** the configuration MUST NOT be considered approved

### Requirement: Dependent coverage eligibility
Source: Product owner's answer 2.

When a group covers dependents on its medical plan, the vision rider MUST cover
dependents using the same age limit as that plan.

#### Scenario: Group covers dependents
- **GIVEN** a group covers dependents on its medical plan
- **WHEN** dependent coverage is configured for the vision rider
- **THEN** the rider MUST use the same age limit as the medical plan

#### Scenario: Dependent age limits do not match
- **GIVEN** the vision rider's dependent age limit differs from the medical plan's
- **WHEN** the rider configuration is reviewed
- **THEN** the rider's age limit MUST match the medical plan's

### Requirement: New-hire coverage start
Source: Product owner's answer 3.

A new hire in a waiting period MUST receive the vision rider when their medical
coverage starts.

#### Scenario: Medical coverage starts
- **GIVEN** a new hire is in a waiting period
- **WHEN** their medical coverage starts
- **THEN** their vision rider coverage MUST start

#### Scenario: Medical coverage has not started
- **GIVEN** a new hire is in a waiting period and their medical coverage has not started
- **WHEN** their rider coverage start is determined
- **THEN** the rider MUST start when their medical coverage starts

### Requirement: Go-live readiness
Source: Product owner's answer 5.

A group MUST NOT go live until Fabrikam Vision Services accepts a synthetic
test eligibility file and the eight standard test claims pay as expected.

#### Scenario: Readiness conditions are met
- **GIVEN** Fabrikam Vision Services has accepted a synthetic test eligibility file
- **AND** the eight standard test claims have paid as expected
- **WHEN** go-live readiness is assessed
- **THEN** the group is ready to go live

#### Scenario: A readiness condition fails
- **GIVEN** Fabrikam Vision Services has not accepted the synthetic test eligibility file or one or more of the eight standard test claims did not pay as expected
- **WHEN** go-live readiness is assessed
- **THEN** the group MUST NOT go live

### Requirement: Cancellation before go-live
Source: Product owner's answer 6.

If a group's coverage ends before go-live, the request MUST be canceled and
Fabrikam Vision Services MUST be told to drop the group.

#### Scenario: Group coverage ends before go-live
- **GIVEN** a group's coverage ends before go-live
- **WHEN** that coverage ending is handled
- **THEN** the request is canceled
- **AND** Fabrikam Vision Services is told to drop the group

### Requirement: Mid-year allowances and frequency limits
Source: Product owner's answer 7.

For a rider that starts mid-year, allowances and frequency limits MUST start
fresh on the rider's effective date and MUST NOT be prorated.

#### Scenario: Rider starts mid-year
- **GIVEN** a vision rider starts mid-year
- **WHEN** its allowances and frequency limits take effect
- **THEN** they start fresh on the rider's effective date

#### Scenario: Mid-year values are prorated
- **GIVEN** a vision rider starts mid-year
- **WHEN** its allowances or frequency limits are prorated
- **THEN** the prorated values MUST NOT be used
- **AND** they MUST start fresh on the rider's effective date
