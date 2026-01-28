# Checkpoint-Sorting-and-searching-algorithms1
Algorithm Insertion_Sort
Variables:
    arr : array of integers
    n, i, j, key : integer

Begin
    n ← length(arr)

    For i ← 1 to n-1 do
        key ← arr[i]
        j ← i - 1

        While j ≥ 0 AND arr[j] > key do
            arr[j + 1] ← arr[j]
            j ← j - 1
        EndWhile

        arr[j + 1] ← key
    EndFor
End
