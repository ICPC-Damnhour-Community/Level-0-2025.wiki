# Arrays as Class, Vector Implementation, and STL: Vector & Pairs

Welcome to Week 10! 🎉 This week, you'll explore how arrays can be encapsulated within classes, understand the internal workings of dynamic arrays (vector implementation using arrays), and master the STL’s vector and pair containers for efficient problem-solving. As software engineers, learning to implement data structures ourselves is crucial—not just to understand how each function works but also to use them efficiently in real-world problems. A deep, low-level understanding helps in writing optimized code, making the right trade-offs, and designing scalable systems. Let’s dive in! 🚀

---
> Start this week by watching: [Data Structures: What and Why](https://www.youtube.com/watch?v=N-vU8VZ5ukA) to understand why data structures are fundamental in software development.

## 📚 **Resources**

| 📝 **Topic**                            | **Type**         | 🔗 **Link**                                                                                     |
|-----------------------------------------|------------------|------------------------------------------------------------------------------------------------|
| **STL: Vector & Pair (2024 Session)**               | 🎬 Video         | [▶ Watch Here](https://youtu.be/HtdYBJ2JwAk?si=uRDaG_58sZqEhOml&t=2850)                        |
| **Data Structure: Vector (2024 Session)**  | 🎬 Video         | [▶ Watch Here](https://www.youtube.com/watch?v=0AfDGr5yOFc) [To 01:24:06]                                               |
| **STL: Vector & Pair**                 | 🎬 Video         | [▶ Watch Here](https://www.youtube.com/watch?v=KAS83uXf_8s) [00:00 -> 19:19] & [20:51 -> 23:18] |
| **Data Structure (Vector 1 to 5)**    | 🎬 Playlist      | [▶ Watch Here](https://www.youtube.com/watch?v=wgLnBBreDik&list=PLPt2dINI2MIakv7o9fNNV1yIt9Hr6jXCA&index=3) |
| **Vector, Pairs, Iterators**     | 📄 Article       | [Read Here](https://www.topcoder.com/thrive/articles/Power%20up%20C++%20with%20the%20Standard%20Template%20Library%20Part%20One) |
| **Intro to Data Structures**     | 📄 Article       | [Read Here](https://usaco.guide/bronze/intro-ds?lang=cpp)                                      |
| **Array**                    | 📖 Documentation | [Explore Here](https://cplusplus.com/reference/array/array/)                             |
| **Vector**                  | 📖 Documentation | [Explore Here](https://cplusplus.com/reference/vector/vector/)                                 |
| **Pair**                    | 📖 Documentation | [Explore Here](https://cplusplus.com/reference/utility/pair/pair/)                             |
---

## 🎥 Lecture Session

| 📝 **Topic**              | 🔗 **Link**                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| 🎬 **Recording**          | [Watch](https://youtu.be/)                                                 |
| 📄 **Slides**             | [View](https://icpc-damnhour-community.github.io/Level-0-2025/Week-10/Lecture/Slides.html)                                                |
| 🔍 **Problems**           | Coming Soon                                                                |
| 💻 **Codes and Solutions**| [Codes](https://github.com/example)                                        |

---

## 📄 Practice Sheet

- **Sheet Link**: [Access Problem Sheet](https://vjudge.net/contest/697432)

### **Problems**

| 🔍 **Problem Name** | 🎥 **Video Solution** | 💻 **Code Solution** |
|----------------------|----------------------|----------------------|
| **A - Two Friends** | [Watch Solution](https://youtu.be/I6jHWAYVzGo?t=153) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/A.cpp) |
| **B - Yet Another Broken Keyboard** | [Watch Solution](https://youtu.be/I6jHWAYVzGo?t=1742) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/B.cpp) |
| **C - Cells Arrangement** | [Watch Solution](https://youtu.be/I6jHWAYVzGo?t=3492) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/C.cpp) |
| **D - Farmer John's Card Game** | [Watch Solution](https://youtu.be/I6jHWAYVzGo?t=4463) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/D.cpp) |
| **E - Game of Mathletes** | [Watch Solution](https://youtu.be/Ka76qIA2fzs?t=17) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/E.cpp) |
| **F - Wasted Time** | [Watch Solution](https://youtu.be/Ka76qIA2fzs?t=955) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/F.cpp) |
| **G - Burglar and Matches** | [Watch Solution](https://youtu.be/Ka76qIA2fzs?t=2150) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/G.cpp) |
| **H - Summer Sell-Off** | [Watch Solution](https://youtu.be/Ka76qIA2fzs?t=3340) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/H.cpp) |
| **I - Dislike of Threes** | [Watch Solution](https://youtu.be/VVNiu_khakM?t=0) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/I.cpp) |
| **J - Advantage** | [Watch Solution](https://youtu.be/VVNiu_khakM?t=510) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/J.cpp) |
| **K - Nene's Game** | [Watch Solution](https://youtu.be/VVNiu_khakM?t=1110) | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Sheet-Upsolving/K.cpp) |

---

## 🏆 Weekly Contest
- **Contest Link:** [Access Codeforces Problems](https://codeforces.com/group/SnfUB5k8OZ/contest/591862)
- **Problems Overview:**

| 🔍 Problem |  🎥 Video Tutorial    | 🔗 Code Solution                                                                 |
|---------|-------------------------------------------------|-------------------------------------------------------------------------------|
| **A - [Ramadan Karim](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/A)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=64wa8f_69Mp5E5UG)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/A.cpp) |
| **B - [Marhab Shah Elsom Marhab](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/B)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=eybNQ7_D7W_g9VxD&t=139)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/B.cpp) |
| **C - [Ramadan Ahln](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/C)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=YUqDprLyB8IEjuZ6&t=237)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/C.cpp) |
| **D - [Kol Sana W Ento Taybeen](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/D)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=bBFkaoQsjkG35J6p&t=783)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/D.cpp) |
| **E - [Ramadan Gana](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/E)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=hQ4D-T-WKl5_Q-yx&t=969)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/E.cpp) |
| **F - [Wahawi Ya Wahawi](https://codeforces.com/group/SnfUB5k8OZ/contest/591862/problem/F)** | [Watch Solution](https://youtu.be/3g0zA-D-nyU?si=vGKr7hQptf18ymoz&t=1215)          | [Code](https://github.com/ICPC-Damnhour-Community/Level-0-2025/blob/main/Week-10/Contest-Upsolving/F.cpp) |
## 💬 Community Support

For any questions, join the discussion in our Discord’s **#community-chat**. We’re here to help you every step of the way!

---

✨ **Good luck, and have a great week!** 🎉