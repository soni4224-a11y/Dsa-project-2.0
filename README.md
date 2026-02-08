# Dsa-project-2.0
def detect_mutations(seq1, seq2):
    mutations = []
    i, j = 0, 0

    while i < len(seq1) and j < len(seq2):
        if seq1[i] == seq2[j]:
            i += 1
            j += 1
        else:
            # Substitution
            mutations.append(
                f"Substitution at position {i+1}: {seq1[i]} → {seq2[j]}"
            )
            i += 1
            j += 1

    # Remaining characters (Insertion or Deletion)
    while i < len(seq1):
        mutations.append(
            f"Deletion at position {i+1}: {seq1[i]} removed"
        )
        i += 1

    while j < len(seq2):
        mutations.append(
            f"Insertion at position {j+1}: {seq2[j]} added"
        )
        j += 1

    return mutations


# Example DNA sequences
dna_seq1 = "ATGCCGT"
dna_seq2 = "ATGACGTT"

# Detect mutations
result = detect_mutations(dna_seq1, dna_seq2)

# Display results
print("Detected Mutations:")
for m in result:
    print(m)
