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

# Example usage for both functions
# radius_value = 5
# circumference_result = calculate_circumference(radius_value)
# area_result = calculate_area(radius_value)
# print(f"The circumference for a radius of {radius_value} is: {circumference_result}")
# print(f"The area for a radius of {radius_value} is: {area_result}")
        
    area = math.pi * (radius ** 2)
    return area

# Example usage for both functions
# radius_value = 5
# circumference_result = calculate_circumference(radius_value)
# area_result = calculate_area(radius_value)
# print(f"The circumference for a radius of {radius_value} is: {circumference_result}")
# print(f"The area for a radius of {radius_value} is: {area_result}")
