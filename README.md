from collections import deque

# Initialize a new queue (deque object)
task_queue = deque()

# Add elements to the right end (enqueue operation)
task_queue.append("Task A: Process Image")
task_queue.append("Task B: Send Email")
task_queue.append("Task C: Database Backup")

print(f"Initial Queue: {task_queue}")

# Remove the first element (dequeue operation)
first_task = task_queue.popleft()

print(f"Processed Task: {first_task}")
print(f"Queue after processing: {task_queue}")radius
    return circumference

# Function to calculate the area of a circle - NEW FEATURE
def calculate_area(radius):
    """
    Calculates the area of a circle.
    Formula: A = pi * r^2
    """
    if radius < 0:
        return "Error: Radius cannot be negative."
        
    area = math.pi * (radius ** 2)
    return area
