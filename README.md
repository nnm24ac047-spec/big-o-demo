"""Count the basic operations of common algorithms to see Big O in action."""
import random


def constant_access(data):          # O(1)
    _ = data[0]
    return 1


def binary_search(data, target):    # O(log n), data must be sorted
    low, high, ops = 0, len(data) - 1, 0
    while low <= high:
        mid = (low + high) // 2
        ops += 1
        if data[mid] == target:
            break
        if data[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return ops


def linear_search(data, target):    # O(n)
    ops = 0
    for value in data:
        ops += 1
        if value == target:
            break
    return ops


def merge_sort(data):               # O(n log n)
    if len(data) <= 1:
        return data, 0
    mid = len(data) // 2
    left, left_ops = merge_sort(data[:mid])
    right, right_ops = merge_sort(data[mid:])
    merged, i, j, ops = [], 0, 0, left_ops + right_ops
    while i < len(left) and j < len(right):
        ops += 1
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    return merged + left[i:] + right[j:], ops


def bubble_sort(data):              # O(n^2)
    items, ops = data[:], 0
    for end in range(len(items) - 1, 0, -1):
        for i in range(end):
            ops += 1
            if items[i] > items[i + 1]:
                items[i], items[i + 1] = items[i + 1], items[i]
    return items, ops


def main():
    random.seed(1)
    names = ["n", "O(1)", "O(log n)", "O(n)", "O(n log n)", "O(n^2)"]
    print("".join(f"{name:>12}" for name in names))
    for n in (10, 100, 1000, 4000):
        ordered = list(range(n))
        shuffled = random.sample(ordered, n)
        row = [
            n,
            constant_access(ordered),
            binary_search(ordered, n - 1),   # search for the last item
            linear_search(ordered, n - 1),
            merge_sort(shuffled)[1],
            bubble_sort(shuffled)[1],
        ]
        print("".join(f"{value:>12}" for value in row))


if __name__ == "__main__":
    main()