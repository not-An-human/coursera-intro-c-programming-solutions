# Introductory C Programming

[Coursera course](https://www.coursera.org/organizations/dypiu/specializations/c-programming)

The course has four modules. Module 1 has no programming assignments. For each
of Modules 2–4, upload `answers.zip` as the Coursera lab's home archive, then
run that module's commands in the lab terminal. The commands commit and push
the archive contents before running `grade` in each assignment directory.

## Module 2

Assignments 00–10 and the Module 2 card projects:

Upload `answers.zip` as the home archive before running this block.

```bash
cd ~/learn2prog
git add -A
git commit -m "Complete Module 2 assignments"
git push

for assignment in \
  00_hello 01_apple 02_code1 03_code2 04_compile 05_squares \
  06_rect 07_retirement 08_testing 09_testing2 10_gdb \
  c2prj1_cards c2prj2_testing
do
  (cd "$HOME/learn2prog/$assignment" && grade) || break
done
```

## Module 3

Assignments 11–23 and the Module 3 deck/evaluation projects:

Upload `answers.zip` as the home archive before running this block.

```bash
cd ~/learn2prog
git add -A
git commit -m "Complete Module 3 assignments"
git push

for assignment in \
  11_read_ptr1 12_read_ptr2 13_read_arr1 14_array_max \
  15_tests_subseq 16_subseq 17_read_arr2 18_reverse_str \
  19_bits_arr 20_rot_matrix 21_read_rec1 22_tests_power \
  23_power_rec c3prj1_deck c3prj2_eval
do
  (cd "$HOME/learn2prog/$assignment" && grade) || break
done
```

## Module 4

Assignments 24–34 and the Module 4 poker projects:

Upload `answers.zip` as the home archive before running this block.

```bash
cd ~/learn2prog
git add -A
git commit -m "Complete Module 4 assignments"
git push

for assignment in \
  24_read_arr3 25_break_encr 26_tests_matrix_input \
  27_matrix_input 28_fix_vg_encr 29_outname 30_sort_lines \
  31_minesweeper 32_kvs 33_counts 34_put_together \
  c4prj1_deck c4prj2_input c4prj3_finish
do
  (cd "$HOME/learn2prog/$assignment" && grade) || break
done
```

