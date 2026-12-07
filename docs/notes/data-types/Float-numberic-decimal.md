Why does the plan require NUMERIC (or DECIMAL) for prices and order totals instead of FLOAT, and what concrete bug can happen in a shop if you use FLOAT?

float is not deprecated in C++ or PostgreSQL, and the issue isn't just "excess decimal numbers." Binary float (IEEE 754) represents numbers in base-2, so decimal fractions like 0.1 cannot be stored exactly—causing tiny rounding errors that accumulate across line items, discounts, and totals. NUMERIC (or DECIMAL) stores exact decimal digits with fixed precision and scale, making it safe for money.
