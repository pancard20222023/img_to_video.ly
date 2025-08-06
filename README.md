from moviepy.editor import ImageSequenceClip

# Set the folder where your images are stored
image_folder = "images/"
# List your images in order
image_files = ["img1.jpg", "img2.jpg", "img3.jpg"]  # Replace with your file names

# Create full paths for each image
image_paths = [image_folder + img for img in image_files]

# Create the video clip
clip = ImageSequenceClip(image_paths, fps=2)  # Adjust fps for speed

# Export the video
clip.write_videofile("output_video.mp4", codec="libx264")
