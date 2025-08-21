class Solution(object):<br>
    def twoSum(self, nums, target):<br>
        for i in range(len(nums)):<br>
            for j in range(i + 1, len(nums)):<br>
                if nums[i] + nums[j] == target:<br>
                    return (i, j)
