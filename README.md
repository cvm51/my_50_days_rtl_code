Example ke liye hum 3-variable Boolean function lenge:
\[
F(A,B,C)=\Sigma m(1,3,5,7)
\]

K-Map simplification ke baad:
\[
F=C
\]


module kmap (
    input A,
    input B,
    input C,
    output F
);

// Original Boolean expression
assign F = (~A & ~B & C) |
           (~A &  B & C) |
           ( A & ~B & C) |
           ( A &  B & C);

// K-Map simplified expression: F = C

endmodule
