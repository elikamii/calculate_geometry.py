# calculate_geometry.py
import math

# Function to calculate the circumference of a circle
def calculate_circumference(radius):
    """
    Calculates the circumference (perimeter) of a circle.
    Formula: C = 2 * pi * r
    """
    if radius < 0:
        return "Error: Radius cannot be negative."
    
    circumference = 2 * math.pi * radius
    return circumference

# Example usage
# radius_value = 5
# result = calculate_circumference(radius_value)
# print(f"The circumference for a radius of {radius_value} is: {result}")
