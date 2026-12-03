# CodeForces Practice Log

my competitive programming solutions, mostly [Codeforces](https://codeforces.com/) problems in C++ and C#

[my writeups](https://sheheryar.xyz/projects) · [C++ solutions](cpp/) · [C# solutions](csharp/)

<img src="docs/solutions.png" width="760" alt="Bar chart of every solution file in the repo by line count, coloured by language: C++, C# and one Python file">

*everything in here, by size*

## What is it?

a practice archive, not a library. files are named after the problem they solve (like [`cpp/problem_c.cpp`](cpp/problem_c.cpp)), and the extra numbered files are retries or different approaches to the same problem. i keep every attempt as i wrote it instead of cleaning them up, so u can see how my approach changed.

## Whats in here

| file | what it uses |
|---|---|
| [`cpp/problem_c.cpp`](cpp/problem_c.cpp) | two sweeps, one from each side |
| [`cpp/problem_new.cpp`](cpp/problem_new.cpp) | DP over days and streak length |
| [`cpp/problem_x.cpp`](cpp/problem_x.cpp) | combinatorics with [binomial coefficients](https://cp-algorithms.com/combinatorics/binomial-coefficients.html) |
| [`cpp/problem__.cpp`](cpp/problem__.cpp) | casework, checking one arm and then two |
| [`csharp/solution_2.cs`](csharp/solution_2.cs) | trying every pair of digits and tracking the best string ending in each |
| [`cpp/`](cpp/), [`csharp/`](csharp/), [`problem_f.py`](problem_f.py) | the rest |

## Running one

```bash
g++ -O2 -std=c++17 cpp/problem_c.cpp -o sol && ./sol < input.txt
```

for the C# ones, drop the file into a console project with the [.NET SDK](https://dotnet.microsoft.com/download) and `dotnet run`.

useful stuff i keep going back to: [cp-algorithms](https://cp-algorithms.com/) and the [Codeforces problemset](https://codeforces.com/problemset).

## License

[MIT](LICENSE)

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/CodeForces-1)
