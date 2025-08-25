# Sort-colours
# leetcode 75 solution
class Solution(object):
    def sortColors(self, nums):
        """
        :type nums: List[int]
        :rtype: None Do not return anything, modify nums in-place instead.
        """
        count = [0] * 3
        for num in nums:
            count[num] += 1
        i = 0
        for color, freq in enumerate(count):
            for _ in range(freq):
                nums[i] = color
                i += 1
               
