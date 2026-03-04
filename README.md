# Tree-2-DS
Practice program
# Node class
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

# Postorder function
def postorder(root):
    if root is None:
        return
    postorder(root.left)        # Visit left subtree
    postorder(root.right)       # Visit right subtree
    print(root.data, end=" ")   # Print root


# Example usage
root = Node(1)
root.left = Node(2)
root.right = Node(3)
root.left.left = Node(4)
root.left.right = Node(5)

postorder(root)
Output: 
4 5 2 3 1
