graph TD
START --> A1_Q1
A1_Q1 --> A1_D1
A1_D1 --> A1_Q2_HIGH
A1_D1 --> A1_Q2_LOW
A1_Q2_HIGH --> A1_Q3 --> A1_R1 --> A2_Q1
A1_Q2_LOW --> A1_Q4 --> A1_R2 --> A2_Q1
A2_Q1 --> A2_D1
A2_D1 --> A2_Q2_HIGH --> A2_Q3 --> A2_R1 --> A3_Q1
A2_D1 --> A2_Q2_LOW --> A2_Q4 --> A2_R2 --> A3_Q1
A3_Q1 --> A3_Q2 --> A3_Q3 --> A3_R1 --> SUMMARY --> END
